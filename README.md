# Демо-проект онлайн магазина
![screenshot](/sample-img/screenshot.png)

**Демо:** https://tatiankoko.github.io/online-store/

## Описание проекта
Учебный проект. Трехстраничный сайт, включающий главную страницу, каталог и макет корзины.

## Особенности проекта

- Адаптивность. Сайт корректно отображается на мобильных, планшетах и десктопах.
- Интерактивные элементы. Реализованы плавные CSS-переходы при наведении и других взаимодействиях.

## Использованные технологии

- HTML5;
- CSS3 (Flexbox, Grid);
- SCSS (Sass) — стили написаны на SCSS с использованием парциалов (`_vars.scss`, `_catalog.scss`, `_cart.scss` и др.);
- Git и GitHub для контроля версий.

## Запуск проекта

Скомпилированный `style.css` уже находится в репозитории, поэтому для просмотра сайта достаточно открыть `index.html` в браузере — сборка не требуется.

Если вы планируете менять стили, установите компилятор Sass и запустите слежение за файлами:

```bash
npm install -g sass
sass --watch style.scss:style.css
```

Файл `style.scss` подключает все парциалы (`_vars.scss`, `_catalog.scss`, `_filter.scss`, `_cart.scss`, `_cart-preview.scss`, `_tablet.scss`, `_mobile.scss`) и компилируется в `style.css` вместе с source map (`style.css.map`).

## Скриншоты
![screenshot](/sample-img/Screenshot-cat.png)

![screenshot](/sample-img/Screenshot-cart.png)
