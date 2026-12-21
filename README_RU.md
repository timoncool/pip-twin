<div align="center">

# PiP Twin

**Второе окно с тем же играющим видео для Chrome — свой «картинка в картинке» держишь на мониторе, близнеца выводишь во весь экран на телевизор.**

[![License](https://img.shields.io/github/license/timoncool/pip-twin?style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/timoncool/pip-twin?style=flat-square)](https://github.com/timoncool/pip-twin/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/timoncool/pip-twin?style=flat-square)](https://github.com/timoncool/pip-twin/commits/master)
[![Issues](https://img.shields.io/github/issues/timoncool/pip-twin?style=flat-square)](https://github.com/timoncool/pip-twin/issues)
[![Code size](https://img.shields.io/github/languages/code-size/timoncool/pip-twin?style=flat-square)](https://github.com/timoncool/pip-twin)

**[English](README.md)** · **[Русский](README_RU.md)**

<img src="docs/screenshots/hero.png" width="520" alt="Сверху окно PiP Twin без адресной строки, снизу то же видео во вкладке." />

</div>

PiP Twin — расширение Chrome, которое открывает второе окно с тем же видео, что играет во вкладке. Chrome разрешает ровно одно окно «картинка в картинке» на весь браузер, поэтому близнец — обычное окно расширения без адресной строки. Оно получает уже декодированные кадры страничного `<video>` через `captureStream()`: тот же поток, то же время, полное разрешение, без перекодирования. Для тех, кто смотрит на рабочем мониторе и хочет продублировать картинку на телевизор за спиной.

## Возможности

- **Одно видео на два экрана** — мелкий PiP на мониторе двигаешь как обычно, близнеца разворачиваешь во весь экран на втором.
- **Тот же поток** — `captureStream()` отдаёт декодированные кадры, поэтому картинка идёт синхронно, в полном разрешении, без второй загрузки.
- **Окно без адресной строки** — service worker пересоздаёт всплывающее окно как окно расширения, у которого Chrome не рисует омнибокс.
- **Запоминает место** — позиция, размер и полный экран сохраняются и восстанавливаются при следующем открытии.
- **Управление с клавиатуры** — пауза, перемотка, звук и полный экран прямо из окна близнеца.
- **Работает локально** — ни аккаунтов, ни загрузок наружу, весь код в папке расширения.

## Установка

1. Открой `chrome://extensions`, включи **Режим разработчика** справа сверху.
2. **Загрузить распакованное расширение** → выбери папку этого репозитория.

Расширение нигде не публикуется, работает из папки. Обновление — `git pull` и кнопка «Обновить» на карточке.

## Использование

На странице с играющим видео нажми иконку расширения или **`Alt+Shift+P`**. Ещё раз — близнец закрывается.

| Клавиша | Действие |
| --- | --- |
| `F`, двойной клик | полный экран |
| `Esc` | выйти из полного экрана |
| `Space`, `K` | пауза/плей оригинала |
| `←` / `→` | перемотка на 5 с |
| `J` / `L` | перемотка на 10 с |
| `M` | звук оригинала вкл/выкл |
| `Q` | закрыть близнеца |

## Как это работает

- Клик по иконке инжектит `twin.js` во все фреймы вкладки. Скрипт находит самый большой играющий `<video>`, снимает с него `captureStream()` и открывает окно.
- Окно создаёт страница, но фоновый service worker сразу пересоздаёт его как окно расширения (`chrome.windows.create`, `type: popup`) — у таких окон Chrome не рисует адресную строку.
- Позиция и полный экран хранятся в `chrome.storage.local` и восстанавливаются при следующем открытии.

**Ограничения.** DRM-потоки (Widevine) запрещают `captureStream()` — обычный YouTube работает, платные фильмы нет. Если сайт блокирует всплывающие окна, на иконке появится `!`: разреши всплывающие окна для сайта и нажми ещё раз.

## Другие проекты [@timoncool](https://github.com/timoncool)

| Проект | Описание |
|--------|----------|
| [ScreenSavy.com](https://github.com/timoncool/ScreenSavy.com) | Генератор эмбиент-экранов для любого дисплея |
| [VideoSOS](https://github.com/timoncool/videosos) | AI-видеопродакшн в браузере |
| [GitLife](https://github.com/timoncool/gitlife) | Жизнь в неделях — интерактивный календарь |
| [Bulka](https://github.com/timoncool/Bulka) | Платформа лайв-кодинга музыки |
| [telegram-api-mcp](https://github.com/timoncool/telegram-api-mcp) | Telegram Bot API как MCP-сервер |
| [ACE-Step Studio](https://github.com/timoncool/ACE-Step-Studio) | AI-студия музыки — песни, вокал, каверы, клипы |

## Авторы

- **Nerual Dreming** — [Telegram](https://t.me/nerual_dreming) | [neuro-cartel.com](https://neuro-cartel.com) | [ArtGeneration.me](https://artgeneration.me)

## Поддержать автора

Я создаю опенсорс софт и занимаюсь исследованиями в области ИИ. Большая часть всего, что я делаю, находится в открытом доступе. Ваши пожертвования позволяют мне создавать и исследовать больше, не отвлекаясь на поиск еды для продолжения существования =)

<!-- donate:start -->
<p>
<a href="https://app.lava.top/products/b2b5622d-76aa-4f3f-a551-863974877dc5/46fa7e6f-7a34-4c7c-b171-fab47d03eae0?currency=USD"><img src=".github/donate/ru-lava-button-0bfddc4f.svg" alt="Из любой страны, в том числе из Китая. Разовый донат · Ежемесячная поддержка. Visa · Mastercard · Apple Pay · PayPal · JCB · Diners Club · Discover · PIX · SEPA · iDEAL / Wero · Bancontact · MB WAY · «Мир» · СБП" width="450"></a>&nbsp;&nbsp;<a href="https://boosty.to/neuro_art"><img src=".github/donate/ru-boosty-button-48d10290.svg" alt="Из России, Беларуси и СНГ. Ежемесячная подписка. Visa / Mastercard из любой страны (USD, EUR) · карты РФ («Мир») · СБП · SberPay" width="370"></a>
</p>
<p>
<a href="DONATE.ru.md"><b>Все способы поддержки с инструкциями</b></a> · <a href="https://timoncool.github.io/YuE2-Studio/donate.html">на сайте</a>
</p>
<!-- donate:end -->

## Star History

<a href="https://github.com/timoncool/pip-twin/stargazers">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="docs/stars-dark.svg" />
   <source media="(prefers-color-scheme: light)" srcset="docs/stars-light.svg" />
   <img alt="Star History Chart" src="docs/stars-light.svg" />
 </picture>
</a>

## Лицензия

MIT. Функция `findLargestPlayingVideo()` заимствована из [GoogleChromeLabs/picture-in-picture-chrome-extension](https://github.com/GoogleChromeLabs/picture-in-picture-chrome-extension) (Apache-2.0).
