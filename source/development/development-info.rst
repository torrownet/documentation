Для интеграторов и разработчиков
==================================

Вы можете интегрировать **Torrow** в свои приложения, используя SDK, API и WebHook:

* :ref:`SDK <torrow-sdk>` — для приложений, сайтов и сервисов на TypeScript и JavaScript
* API — для приложений на других языках программирования
* WebHook — для получения событий, связанных с услугой: создание заказа, оплата и т.д.

.. Решения по разделам об SDK:
   - код быстрого старта должен компилироваться с текущими пакетами @torrow/sdk-client и @torrow/sdk-auth;
     при выходе новой версии SDK проверьте его;
   - примеры даны списком, а не таблицей: в теме сайта текст ячеек не переносится и ссылки уходят за край.
     Таблица подойдёт, если перенос в теме исправят;
   - подзаголовки сделаны через rubric: обычные заголовки сдвинут автоматический якорь #id2 раздела
     «Прямые интеграции». Заголовки подойдут, если у старых разделов появятся постоянные метки;
   - руководства SDK сюда не копируются, на них даны ссылки: они меняются с версиями SDK.

.. _torrow-sdk:

SDK для TypeScript и JavaScript
--------------------------------

**Torrow SDK** — готовые пакеты npm для приложений, сайтов и сервисов, которые работают с Torrow: вход пользователей, заметки, контакты, услуги, онлайн-запись. SDK бесплатный, работает в Node.js 18 и новее и в браузере.

Основные пакеты:

* `@torrow/sdk-client <https://www.npmjs.com/package/@torrow/sdk-client>`__ — вызовы API, типы данных и обработка ошибок
* `@torrow/sdk-auth <https://www.npmjs.com/package/@torrow/sdk-auth>`__ — вход пользователя, хранение и обновление токенов

Дополнительные пакеты:

* `@torrow/sdk-docs <https://www.npmjs.com/package/@torrow/sdk-docs>`__ — описание методов и полей для ИИ-агентов и MCP-серверов
* `@torrow/sdk-brand-assets <https://www.npmjs.com/package/@torrow/sdk-brand-assets>`__ — иконки мессенджеров и сайтов
* `@torrow/sdk-case-action-texts <https://www.npmjs.com/package/@torrow/sdk-case-action-texts>`__ — тексты уведомлений о заказах на русском и английском языках

.. _torrow-sdk-quickstart:

.. rubric:: Быстрый старт

1. Установите пакеты:

   .. code-block:: bash

      npm install @torrow/sdk-client @torrow/sdk-auth

2. Создайте файл ``quickstart.mts`` и замените ``user@example.com`` на почту своей учётной записи Torrow:

   .. code-block:: typescript

      import { createInterface } from "node:readline/promises";
      import { TokenSessionStatus, TorrowAuth } from "@torrow/sdk-auth";
      import { FileTokenStorage } from "@torrow/sdk-auth/node";
      import { AccountType, TorrowSdkError, TorrowSdkErrorCategory } from "@torrow/sdk-client";

      // 1. Сессия: токены хранятся в файле и обновляются SDK сами.
      const options = { tokenStorage: new FileTokenStorage("./.torrow-session.json"), userAgent: "my-app/1.0" };
      let { client, session } = await TorrowAuth.connect(options);

      // 2. Вход — только если сохранённых токенов нет или они истекли.
      if (session.status === TokenSessionStatus.Unauthenticated || session.status === TokenSessionStatus.Expired) {
        const terminal = createInterface({ input: process.stdin, output: process.stdout });
        ({ client, session } = await TorrowAuth.loginWithOtp({
          ...options,
          account: { accountType: AccountType.Email, accountName: "user@example.com" },
          onCodeSent: (challenge) => console.log(`Код отправлен на ${challenge.accountName}`),
          getCode: () => terminal.question("Код из письма: "),
        }));
        terminal.close();
      }

      // 3. Первый вызов и 4. обработка ошибки.
      try {
        const profiles = await client.user.profiles.list();
        console.log("Профили:", profiles.map((profile) => profile.name));
      } catch (error) {
        if (error instanceof TorrowSdkError && error.category === TorrowSdkErrorCategory.AuthenticationRequired) {
          console.error("Нужен повторный вход");
        } else if (error instanceof TorrowSdkError) {
          // message безопасен для журнала; serverError — ответ сервера (текст для человека — serverError.message).
          console.error(error.message, error.serverError?.message);
        } else {
          throw error;
        }
      }

3. Запустите файл и введите код из письма:

   .. code-block:: bash

      npx tsx quickstart.mts

Программа выведет названия ваших профилей. При следующем запуске код не понадобится, пока действует сохранённая сессия.

.. note:: **Важно.** Файл ``.torrow-session.json`` даёт доступ к вашей учётной записи. Не публикуйте его и добавьте в ``.gitignore``.

.. _torrow-sdk-connection:

.. rubric:: Способы подключения

* **Без входа** — ``new TorrowClient()``. Доступны только публичные данные, например публичная услуга и запись на неё.
* **Вход по коду** — ``TorrowAuth`` из пакета ``@torrow/sdk-auth``, как в примере выше. Подходит приложениям, в которые входят пользователи.
* **Ключ API** — ``new TorrowClient({ apiKey })``. Подходит серверным интеграциям, которые работают от имени одной учётной записи.

.. _torrow-sdk-keys:

.. rubric:: Ключ API и ключ разработчика

Это два разных ключа:

* **Ключ API** даёт доступ к данным вашей учётной записи. Создайте его в приложении Torrow: **Профиль** → **Настройки** → **Интеграции**. Ключ показывается один раз, поэтому сразу сохраните его. Это секрет: не размещайте его в коде сайта или мобильного приложения.
* **Ключ разработчика** — пара ``clientId`` и ``clientSecret``, которая обозначает ваш продукт при входе пользователей. Его можно включать в страницы, виджеты и мобильные приложения. В SDK он передаётся в параметре ``appCredentials``.

В SDK встроен общий ключ разработчика. Он подходит только для знакомства, разработки и проверки, число входов с ним может быть ограничено. До передачи продукта пользователям бесплатно получите собственный ключ:

#. Напишите в поддержку Torrow: в `Telegram <https://t.me/TorrowSupport>`__ или на support@torrow.net
#. Укажите организацию (физическому лицу — фамилию, имя и отчество), ссылку на сайт, контактное лицо с должностью, телефон, электронную почту, название и назначение продукта
#. Не позднее чем через неделю вы получите ключ или отказ

.. _torrow-sdk-release:

.. rubric:: Перед выпуском продукта

* Замените встроенный ключ разработчика собственным. Он нужен, даже если продукт работает без входа пользователя.
* Сообщите пользователям, что продукт работает на сервисе Torrow, и дайте ссылку на `пользовательское соглашение <https://info.torrow.net/useragreement>`__.
* Если страница размещена на вашем домене, настройте прокси: сервер Torrow принимает запросы браузера только со страниц сайтов Torrow. Как это сделать, описано в `руководстве по примерам для браузера <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/browser/README.md>`__. Серверным приложениям прокси не нужен.
* Прочитайте условия лицензии SDK в файле ``LICENSE`` внутри пакета.

.. _torrow-sdk-examples:

Примеры использования SDK
----------------------------

Готовые примеры и руководства собраны в открытом репозитории `torrow-sdk-examples <https://github.com/torrowtechnologies/torrow-sdk-examples>`__.

.. note:: **Важно.** Примеры работают с настоящим сервисом torrow.net и создают в учётной записи реальные элементы. Зарегистрируйте для них отдельную тестовую учётную запись. Пример удаляет созданное сам, но если его прервать, элементы останутся.

.. rubric:: Как запустить

Нужны Git и Node.js 20.6 или новее.

1. Скачайте репозиторий, установите зависимости и создайте файл настроек:

   .. code-block:: bash

      git clone https://github.com/torrowtechnologies/torrow-sdk-examples.git
      cd torrow-sdk-examples
      npm install
      cp .env.example .env

2. Укажите в файле ``.env`` почту тестовой учётной записи: ``TORROW_AUTH_ACCOUNT_NAME=...``
3. Запустите пример и введите код из письма:

   .. code-block:: bash

      npx tsx --env-file=.env examples/node/item-notes/notes-crud.ts

Остальные примеры для Node.js запускаются так же, меняется только путь к файлу. Примеры для браузера запускаются отдельно и открываются по адресу ``http://localhost:5173/``:

.. code-block:: bash

   npm --prefix examples/browser install
   npm --prefix examples/browser run dev

.. rubric:: Примеры для Node.js

* `Вход по коду и выход <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/auth/functional/login.ts>`__
* `Заметка: создать, прочитать, изменить, удалить <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/item-notes/notes-crud.ts>`__
* `Контакт: создать, прочитать, изменить, удалить <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/item-contacts/contacts-crud.ts>`__
* `Услуга: создать, прочитать, изменить, удалить <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/item-services/services-crud.ts>`__
* `Онлайн-запись гостя <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/booking/via-wizard/start-with-presets.ts>`__ — владелец создаёт услугу с мастерами, гость без входа выбирает время и оформляет заказ
* `«Мои записи» гостя <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/booking/via-wizard/my-bookings.ts>`__ — статус записи, срок отмены и отмена
* `Обработка ошибки: время уже занято <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/errors/server-error-booking-conflict.ts>`__
* `Настройка WebHook <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/node/integration/webhook-integration-crud.ts>`__ — создание, изменение и удаление настройки; доставку событий пример не проверяет

.. rubric:: Примеры для браузера

* `Виджет онлайн-записи для сайта <https://github.com/torrowtechnologies/torrow-sdk-examples/tree/main/examples/browser/booking-widget>`__
* `Статус гостевого заказа и ссылка на оплату <https://github.com/torrowtechnologies/torrow-sdk-examples/tree/main/examples/browser/guest-order>`__
* `Вход пользователя на странице <https://github.com/torrowtechnologies/torrow-sdk-examples/tree/main/examples/browser/spa-auth>`__

.. rubric:: Документация SDK

* `Все примеры с описаниями <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/examples/README.md>`__
* `Понятия Torrow и SDK <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/docs/concepts.md>`__
* `Руководства <https://github.com/torrowtechnologies/torrow-sdk-examples/tree/main/docs/guides>`__: вход и сессия, онлайн-запись, обработка ошибок и другие
* `Список методов <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/docs/agents/sdk-methods.md>`__
* `Изменения по версиям <https://github.com/torrowtechnologies/torrow-sdk-examples/blob/main/CHANGELOG.md>`__
* `Сообщить об ошибке <https://github.com/torrowtechnologies/torrow-sdk-examples/issues>`__ — сообщения видны всем, не прикладывайте к ним токены, ключи и персональные данные

Swagger
----------------------------

Swagger вы можете найти по адресу: https://torrow.net/swagger/index.html

Пример кода с вызовом API
----------------------------

Пример кода с последовательностью вызовов на Kotlin: https://github.com/torrowtechnologies/torrow-api-kotlin-sample/blob/main/src/main/kotlin/Main.kt


WebHook
----------------------------

В настройках услуги вы можете указать WebHook на различные события, связанные с услугой (создание заказа, оплата и т.д.). 
Данная возможность позволяет интегрировать сервис Torrow с любыми внешними системами (AmoCrm, 1C и т.д.). 
Интеграция может быть еще проще, если использовать сервисы интеграции, например Albato_.

.. _Albato: https://albato.ru/

#. Откройте услугу, для которой нужно настроить WebHook
#. Раскройте блок "Общие настройки"
#. Найдите поле "Интеграции" и нажите на него
#. Включите WebHook и задайте его параметры.

Прямые интеграции
---------------------------

В сервисе Torrow реализованы прямые интеграции через процессы n8n_ с некоторыми внешними сервисами: AmoCrm, GreenApi, Whazzap24, TTLock.
При необходимости, мы можем запустить ваши **n8n** процессы на нашем n8n_ сервисе после проверки.

.. _n8n: https://docs.n8n.io/

.. raw:: html
   
   <torrow-widget
      id="torrow-widget"
      url="https://web.torrow.net/app/tabs/tab-search/service;id=103edf7f8c4affcce3a659502c23a?closeButtonHidden=true&tabBarHidden=true"
      modal="right"
      modal-active="false"
      show-widget-button="true"
      button-text="Заявка эксперту"
      modal-width="550px"
      button-style = "rectangle"
      button-size = "60"
      button-y = "top"
   ></torrow-widget>
   <script src="https://cdn-public.torrow.net/widget/torrow-widget.min.js" defer></script>

.. raw:: html

   <!-- <script src="https://code.jivo.ru/widget/m8kFjF91Tn" async></script> -->