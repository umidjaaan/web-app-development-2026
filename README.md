# Разработка интернет-приложений (РИП), 2026

Приложение «Амфора» — тема «Оценка торговых связей по статистике импортных находок».
Роли: **гость** (просмотр) и **историк** (102 пользователя: добавление, публикация, удаление своих категорий импорта, лайки).

## Бэкенд (этот репозиторий) — 4 ветки

| Ветка | ЛР | Содержание |
|---|---|---|
| [`ssr-templates`](../../tree/ssr-templates) | ЛР1 | Go + Gin, HTML-шаблоны, MinIO, страницы: лента, добавление, каталог |
| [`postgres-gorm`](../../tree/postgres-gorm) | ЛР2 | PostgreSQL + GORM + Adminer, таблицы users / import_categories / likes, логическое удаление |
| [`rest-api`](../../tree/rest-api) | ЛР3 | REST веб-сервис (JSON), MinIO для изображений и видео, коллекция Postman |
| [`jwt-auth-swagger`](../../tree/jwt-auth-swagger) | ЛР4 | JWT + чёрный список в Redis, bcrypt, Swagger с `operationId` для кодогенерации, диаграммы |

Переключиться: `git checkout jwt-auth-swagger`.

## Фронтенд — отдельный репозиторий

[amphora-frontend](https://github.com/umidjaaan/amphora-frontend) (React + TypeScript):

| Ветка | ЛР | Содержание |
|---|---|---|
| [`guest-spa-mock`](https://github.com/umidjaaan/amphora-frontend/tree/guest-spa-mock) | ЛР5 | лента и плитка для гостя, React-Bootstrap, mock-данные |
| [`redux-auth-codegen`](https://github.com/umidjaaan/amphora-frontend/tree/redux-auth-codegen) | ЛР6 | Redux Toolkit, thunk, кодогенерация API (axios), вход/выход, добавление и публикация, лайки |
| [`pwa-pages-https`](https://github.com/umidjaaan/amphora-frontend/tree/pwa-pages-https) | ЛР7 | адаптивность, PWA, GitHub Pages (mock): <https://umidjaaan.github.io/amphora-frontend/>, HTTPS и доступ с телефона по IP, deployment-диаграмма |

## Диаграммы (`docs/`, ветка `jwt-auth-swagger`)

Все в одном файле [docs/amphora_diagrams.drawio](docs/amphora_diagrams.drawio):
прецеденты, ER, классы бэкенда, классы фронтенда, последовательность.
