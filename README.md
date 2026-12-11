# blog_dj

基于 Django 的个人博客 / 后端学习项目，使用 Django REST Framework 提供接口，并通过 uWSGI 部署。

## 技术栈

- Python 3 / Django 2.1.15 / Django REST Framework 3.10.2
- MySQL、Redis、Celery、django-cors-headers
- uWSGI（配置见 `uwsgi/`）

## 目录结构

- `blog_dj/` — Django 项目配置与子应用（`apps/apptest` 为接口示例）
- `blog_dj/settings/` — dev / prod 多环境配置
- `blog_dj/utils/` — 数据库、文件、Excel、FTP/SSH 等通用工具
- `scripts/` — 数据处理与运维脚本
- `docs/` — Django、Pandas 等学习笔记
- `uwsgi/` — uWSGI 启动配置

## 本地运行

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py runserver 0.0.0.0:8000
```

访问 `http://127.0.0.1:8000/test` 返回示例 JSON：`{"code": "200", "msg": "ok"}`。

## 生产运行

将 `DJANGO_SETTINGS_MODULE` 切到 `blog_dj.settings.prod`，再执行：

```bash
uwsgi --ini uwsgi/uwsgi.ini
```

## 说明

项目以学习与积累为主，当前仅包含示例接口；`settings/dev.py` 中的 `SECRET_KEY`、`DEBUG=True` 等仅适用于本地开发，部署前请改为环境变量配置。
