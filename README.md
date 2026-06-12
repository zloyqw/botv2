# IvaslaviaBot

Telegram-бот для розыгрышей с веб-админкой.

- `v2/services/bot` — клиентский Telegram-бот (aiogram 3)
- `v2/services/admin` — админ API и веб-панель (FastAPI)
- `v2/shared` — доменная модель и SQLAlchemy-сущности

## Быстрый старт

1. Скопируйте переменные окружения:

```bash
cp .env.example .env
```

Отредактируйте `.env`: укажите `BOT_TOKEN`, `SECRET_KEY` и пароль PostgreSQL.

2. Запустите сервисы:

```bash
docker compose up --build
```

3. Проверьте health endpoint:

- http://localhost:8000/health

4. Создайте первого администратора:

```bash
docker compose exec admin-api python -m v2.scripts.create_admin
```

5. Откройте админ-панель:

- http://localhost:8000/admin

## Структура

- `v2/services/admin/app/main.py` — точка входа admin API
- `v2/services/bot/app/main.py` — точка входа Telegram-бота
- `v2/shared/db/models.py` — схема данных
- `v2/alembic/` — миграции базы данных

## Миграции

Миграции применяются автоматически при запуске `admin-api`.

Вручную:

```bash
docker compose exec admin-api alembic upgrade head
```

## Тестирование

```bash
cd v2/services/admin
pip install -r requirements.txt -r requirements-test.txt
pytest
```

## Лицензия

MIT
