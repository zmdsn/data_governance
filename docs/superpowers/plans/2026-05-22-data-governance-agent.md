# 数据治理智能体实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**目标：** 构建一个自动化数据治理智能体，实现全域数据探查、数据质量检测、敏感数据识别三大核心功能

**架构：** 单体分层架构，采用Python全栈技术栈（FastAPI + Vue3），插件化数据源接入，异步任务调度

**技术栈：** FastAPI、Pydantic、SQLAlchemy、Celery、Redis、PostgreSQL、Vue3、Element Plus

---

## 文件结构

```
data-governance-agent/
├── backend/
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py                    # API依赖项
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── datasources.py         # 数据源管理API
│   │       ├── tasks.py               # 任务管理API
│   │       ├── metadata.py            # 元数据查询API
│   │       ├── quality.py             # 质量检测API
│   │       └── sensitive.py           # 敏感识别API
│   ├── core/
│   │   ├── __init__.py
│   │   ├── datasource/
│   │   │   ├── __init__.py
│   │   │   ├── base.py                # 数据源适配器基类
│   │   │   ├── mysql.py               # MySQL适配器
│   │   │   ├── postgres.py            # PostgreSQL适配器
│   │   │   └── factory.py             # 适配器工厂
│   │   ├── engine/
│   │   │   ├── __init__.py
│   │   │   ├── metadata/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── collector.py       # 元数据采集器
│   │   │   │   └── analyzer.py        # 数据分布分析器
│   │   │   ├── quality/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── rules.py           # 质量规则定义
│   │   │   │   ├── detector.py        # 质量检测器
│   │   │   │   └── scorer.py          # 质量评分器
│   │   │   └── sensitive/
│   │   │       ├── __init__.py
│   │   │       ├── patterns.py        # 敏感数据正则规则
│   │   │       ├── classifier.py      # 敏感数据分类器
│   │   │       └── detector.py        # 敏感数据检测器
│   │   └── scheduler/
│   │       ├── __init__.py
│   │       └── task_manager.py        # 任务调度器
│   ├── models/
│   │   ├── __init__.py
│   │   ├── datasource.py              # 数据源模型
│   │   ├── metadata.py                # 元数据模型
│   │   ├── quality.py                 # 质量检测模型
│   │   └── sensitive.py               # 敏感识别模型
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── datasource.py              # 数据源Schema
│   │   ├── task.py                    # 任务Schema
│   │   ├── metadata.py                # 元数据Schema
│   │   ├── quality.py                 # 质量检测Schema
│   │   └── sensitive.py               # 敏感识别Schema
│   ├── services/
│   │   ├── __init__.py
│   │   ├── datasource_service.py      # 数据源服务
│   │   ├── task_service.py            # 任务服务
│   │   ├── metadata_service.py        # 元数据服务
│   │   ├── quality_service.py         # 质量检测服务
│   │   └── sensitive_service.py       # 敏感识别服务
│   ├── tasks/
│   │   ├── __init__.py
│   │   ├── celery_app.py              # Celery应用配置
│   │   ├── metadata_tasks.py          # 元数据采集任务
│   │   ├── quality_tasks.py           # 质量检测任务
│   │   └── sensitive_tasks.py         # 敏感识别任务
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── security.py                # 加密工具
│   │   └── retry.py                   # 重试装饰器
│   ├── config.py                      # 配置管理
│   ├── main.py                        # FastAPI应用入口
│   ├── requirements.txt               # Python依赖
│   └── pytest.ini                     # pytest配置
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   ├── index.ts
│   │   │   ├── datasource.ts          # 数据源API
│   │   │   ├── task.ts                # 任务API
│   │   │   ├── metadata.ts            # 元数据API
│   │   │   ├── quality.ts             # 质量检测API
│   │   │   └── sensitive.ts           # 敏感识别API
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── PageHeader.vue     # 页面头部组件
│   │   │   │   ├── DataTable.vue      # 数据表格组件
│   │   │   │   └── TaskCard.vue       # 任务卡片组件
│   │   │   └── datasource/
│   │   │       ├── DataSourceForm.vue # 数据源表单
│   │   │       └── DataSourceList.vue # 数据源列表
│   │   ├── views/
│   │   │   ├── datasources/
│   │   │   │   └── index.vue          # 数据源管理页面
│   │   │   ├── tasks/
│   │   │   │   └── index.vue          # 任务管理页面
│   │   │   ├── metadata/
│   │   │   │   └── index.vue          # 元数据浏览页面
│   │   │   ├── quality/
│   │   │   │   └── index.vue          # 质量报告页面
│   │   │   └── sensitive/
│   │   │       └── index.vue          # 敏感报告页面
│   │   ├── stores/
│   │   │   ├── index.ts
│   │   │   ├── datasource.ts          # 数据源状态
│   │   │   └── task.ts                # 任务状态
│   │   ├── router/
│   │   │   └── index.ts               # 路由配置
│   │   ├── main.ts                    # 应用入口
│   │   └── App.vue                    # 根组件
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
├── docker/
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── docker-compose.yml
├── tests/
│   ├── __init__.py
│   ├── conftest.py                    # pytest配置
│   ├── test_datasource.py             # 数据源测试
│   ├── test_metadata.py               # 元数据采集测试
│   ├── test_quality.py                # 质量检测测试
│   └── test_sensitive.py              # 敏感识别测试
├── alembic/
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       └── 001_init.py                # 初始化数据库迁移
├── .env.example                       # 环境变量示例
├── .gitignore
├── README.md
└── pyproject.toml                     # uv项目配置
```

---

## 阶段一：项目初始化和基础设施

### Task 1: 初始化Python项目

**Files:**
- Create: `pyproject.toml`
- Create: `requirements.txt`
- Create: `.env.example`
- Create: `.gitignore`
- Create: `pytest.ini`

- [ ] **Step 1: 创建项目配置文件**

```bash
# 使用uv初始化项目
uv init --name data-governance-agent
```

- [ ] **Step 2: 创建pyproject.toml**

```toml
[project]
name = "data-governance-agent"
version = "0.1.0"
description = "数据治理智能体"
authors = [
    {name = "Your Name", email = "your.email@example.com"}
]
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.110.0",
    "uvicorn[standard]>=0.27.0",
    "pydantic>=2.6.0",
    "pydantic-settings>=2.1.0",
    "sqlalchemy>=2.0.27",
    "alembic>=1.13.0",
    "celery>=5.3.0",
    "redis>=5.0.0",
    "psycopg2-binary>=2.9.9",
    "pymysql>=1.1.0",
    "pandas>=2.2.0",
    "numpy>=1.26.0",
    "python-multipart>=0.0.9",
    "python-jose[cryptography]>=3.3.0",
    "passlib[bcrypt]>=1.7.4",
    "tenacity>=8.2.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0.0",
    "pytest-asyncio>=0.23.0",
    "pytest-cov>=4.1.0",
    "httpx>=0.27.0",
    "faker>=24.0.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.uv]
dev-dependencies = [
    "pytest>=8.0.0",
    "pytest-asyncio>=0.23.0",
    "pytest-cov>=4.1.0",
    "httpx>=0.27.0",
    "faker>=24.0.0",
    "ruff>=0.2.0",
]

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

- [ ] **Step 3: 创建requirements.txt**

```txt
fastapi==0.110.0
uvicorn[standard]==0.27.0
pydantic==2.6.0
pydantic-settings==2.1.0
sqlalchemy==2.0.27
alembic==1.13.0
celery==5.3.0
redis==5.0.0
psycopg2-binary==2.9.9
pymysql==1.1.0
pandas==2.2.0
numpy==1.26.0
python-multipart==0.0.9
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
tenacity==8.2.0
```

- [ ] **Step 4: 创建环境变量示例文件**

```env
# 应用配置
APP_ENV=development
APP_NAME=数据治理智能体
APP_VERSION=0.1.0
DEBUG=true
SECRET_KEY=your-secret-key-change-this-in-production

# 数据库配置
DATABASE_URL=postgresql://postgres:password@localhost:5432/data_governance

# Redis配置
REDIS_URL=redis://localhost:6379/0

# Celery配置
CELERY_BROKER_URL=redis://localhost:6379/1
CELERY_RESULT_BACKEND=redis://localhost:6379/1

# MinIO配置
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_BUCKET=data-governance

# API配置
API_V1_PREFIX=/api/v1
MAX_UPLOAD_SIZE=10485760
```

- [ ] **Step 5: 创建.gitignore**

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg
MANIFEST

# Virtual Environment
venv/
ENV/
env/
.venv

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# Environment
.env
.env.local

# Database
*.db
*.sqlite3

# Logs
logs/
*.log

# Testing
.pytest_cache/
.coverage
htmlcov/
.tox/

# Frontend
frontend/node_modules/
frontend/dist/
frontend/.env.local

# OS
.DS_Store
Thumbs.db

# Project specific
data/
uploads/
exports/
```

- [ ] **Step 6: 创建pytest配置**

```ini
[pytest]
asyncio_mode = auto
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    -v
    --strict-markers
    --cov=backend
    --cov-report=term-missing
    --cov-report=html
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
```

- [ ] **Step 7: 安装依赖**

```bash
uv sync
```

- [ ] **Step 8: 提交**

```bash
git add pyproject.toml requirements.txt .env.example .gitignore pytest.ini
git commit -m "feat: 初始化Python项目配置"
```

### Task 2: 创建后端目录结构

**Files:**
- Create: `backend/__init__.py`
- Create: `backend/api/__init__.py`
- Create: `backend/core/__init__.py`
- Create: `backend/models/__init__.py`
- Create: `backend/schemas/__init__.py`
- Create: `backend/services/__init__.py`
- Create: `backend/tasks/__init__.py`
- Create: `backend/utils/__init__.py`

- [ ] **Step 1: 创建目录结构**

```bash
mkdir -p backend/{api/v1,core/{datasource,engine/{metadata,quality,sensitive},scheduler},models,schemas,services,tasks,utils}
mkdir -p tests
mkdir -p alembic/versions
```

- [ ] **Step 2: 创建所有__init__.py文件**

```bash
touch backend/__init__.py
touch backend/api/__init__.py backend/api/v1/__init__.py
touch backend/core/__init__.py
touch backend/core/datasource/__init__.py
touch backend/core/engine/__init__.py
touch backend/core/engine/metadata/__init__.py
touch backend/core/engine/quality/__init__.py
touch backend/core/engine/sensitive/__init__.py
touch backend/core/scheduler/__init__.py
touch backend/models/__init__.py
touch backend/schemas/__init__.py
touch backend/services/__init__.py
touch backend/tasks/__init__.py
touch backend/utils/__init__.py
touch tests/__init__.py
```

- [ ] **Step 3: 提交**

```bash
git add backend/
git commit -m "feat: 创建后端目录结构"
```

### Task 3: 配置管理模块

**Files:**
- Create: `backend/config.py`

- [ ] **Step 1: 编写配置类测试**

创建测试文件 `tests/test_config.py`:

```python
from pydantic import ValidationError
import pytest


def test_config_with_valid_env(monkeypatch):
    """测试有效环境变量的配置加载"""
    monkeypatch.setenv("DATABASE_URL", "postgresql://user:pass@localhost:5432/test")
    monkeypatch.setenv("REDIS_URL", "redis://localhost:6379/0")
    monkeypatch.setenv("SECRET_KEY", "test-secret-key")

    from backend.config import settings

    assert settings.DATABASE_URL == "postgresql://user:pass@localhost:5432/test"
    assert settings.REDIS_URL == "redis://localhost:6379/0"
    assert settings.SECRET_KEY == "test-secret-key"


def test_config_missing_secret_key(monkeypatch):
    """测试缺少SECRET_KEY时的错误处理"""
    monkeypatch.delenv("SECRET_KEY", raising=False)

    with pytest.raises(ValidationError):
        from backend.config import settings


def test_config_debug_mode(monkeypatch):
    """测试DEBUG配置"""
    monkeypatch.setenv("DATABASE_URL", "postgresql://user:pass@localhost:5432/test")
    monkeypatch.setenv("REDIS_URL", "redis://localhost:6379/0")
    monkeypatch.setenv("SECRET_KEY", "test-secret-key")
    monkeypatch.setenv("DEBUG", "true")

    from backend.config import settings

    assert settings.DEBUG is True
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_config.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现配置模块**

创建 `backend/config.py`:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """应用配置"""

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore"
    )

    # 应用配置
    APP_NAME: str = "数据治理智能体"
    APP_VERSION: str = "0.1.0"
    DEBUG: bool = False
    SECRET_KEY: str

    # 数据库配置
    DATABASE_URL: str

    # Redis配置
    REDIS_URL: str = "redis://localhost:6379/0"

    # Celery配置
    CELERY_BROKER_URL: str = "redis://localhost:6379/1"
    CELERY_RESULT_BACKEND: str = "redis://localhost:6379/1"

    # MinIO配置
    MINIO_ENDPOINT: str = "localhost:9000"
    MINIO_ACCESS_KEY: str = "minioadmin"
    MINIO_SECRET_KEY: str = "minioadmin"
    MINIO_BUCKET: str = "data-governance"

    # API配置
    API_V1_PREFIX: str = "/api/v1"
    MAX_UPLOAD_SIZE: int = 10485760  # 10MB

    # 任务配置
    MAX_CONCURRENT_TASKS: int = 10
    TASK_TIMEOUT: int = 1800  # 30分钟


settings = Settings()
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_config.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add tests/test_config.py backend/config.py
git commit -m "feat: 添加配置管理模块"
```

### Task 4: 数据库模型

**Files:**
- Create: `backend/models/datasource.py`
- Create: `backend/models/metadata.py`
- Create: `backend/models/quality.py`
- Create: `backend/models/sensitive.py`

- [ ] **Step 1: 创建数据源模型测试**

创建 `tests/test_models/test_datasource.py`:

```python
import pytest
from datetime import datetime
from sqlalchemy import create_engine
from sqlalchemy.orm import Session
from backend.models.datasource import DataSource, DataSourceStatus


@pytest.fixture
def db_session():
    """创建测试数据库会话"""
    engine = create_engine("sqlite:///:memory:")
    from backend.models.base import Base
    Base.metadata.create_all(bind=engine)

    with Session(engine) as session:
        yield session


def test_create_datasource(db_session):
    """测试创建数据源"""
    datasource = DataSource(
        name="测试MySQL",
        type="mysql",
        connection_config={
            "host": "localhost",
            "port": 3306,
            "database": "test",
            "username": "root",
            "password": "password"
        },
        status=DataSourceStatus.ACTIVE
    )

    db_session.add(datasource)
    db_session.commit()
    db_session.refresh(datasource)

    assert datasource.id is not None
    assert datasource.name == "测试MySQL"
    assert datasource.type == "mysql"
    assert datasource.status == DataSourceStatus.ACTIVE
    assert datasource.created_at is not None


def test_datasource_connection_encryption():
    """测试连接配置加密"""
    from backend.utils.security import encrypt_password, decrypt_password

    password = "my_secret_password"
    encrypted = encrypt_password(password)
    decrypted = decrypt_password(encrypted)

    assert encrypted != password
    assert decrypted == password
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_models/test_datasource.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 创建基础模型类**

创建 `backend/models/base.py`:

```python
from datetime import datetime
from sqlalchemy import DateTime, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    """声明式基类"""
    pass


class TimestampMixin:
    """时间戳混入类"""
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False
    )
```

- [ ] **Step 4: 创建数据源模型**

创建 `backend/models/datasource.py`:

```python
from enum import Enum
from sqlalchemy import JSON, String
from sqlalchemy.orm import Mapped, mapped_column

from backend.models.base import Base, TimestampMixin


class DataSourceStatus(str, Enum):
    """数据源状态"""
    ACTIVE = "active"
    INACTIVE = "inactive"
    ERROR = "error"
    SCANNING = "scanning"


class DataSource(Base, TimestampMixin):
    """数据源模型"""
    __tablename__ = "datasources"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    name: Mapped[str] = mapped_column(String(100), nullable=False, index=True)
    type: Mapped[str] = mapped_column(String(50), nullable=False)  # mysql, postgresql, etc.
    connection_config: Mapped[dict] = mapped_column(JSON, nullable=False)
    status: Mapped[DataSourceStatus] = mapped_column(
        String(20),
        default=DataSourceStatus.INACTIVE,
        nullable=False
    )
    description: Mapped[str | None] = mapped_column(String(500))
    last_scan_time: Mapped[str | None] = mapped_column(String(50))
```

- [ ] **Step 5: 创建元数据模型**

创建 `backend/models/metadata.py`:

```python
from sqlalchemy import ForeignKey, JSON, String, BigInteger, Integer
from sqlalchemy.orm import Mapped, mapped_column

from backend.models.base import Base, TimestampMixin


class Database(Base, TimestampMixin):
    """数据库元数据"""
    __tablename__ = "databases"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    datasource_id: Mapped[int] = mapped_column(ForeignKey("datasources.id"), nullable=False)
    name: Mapped[str] = mapped_column(String(100), nullable=False, index=True)
    description: Mapped[str | None] = mapped_column(String(500))
    metadata: Mapped[dict | None] = mapped_column(JSON)  # 版本、字符集等信息


class Table(Base, TimestampMixin):
    """表元数据"""
    __tablename__ = "tables"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    database_id: Mapped[int] = mapped_column(ForeignKey("databases.id"), nullable=False)
    name: Mapped[str] = mapped_column(String(100), nullable=False, index=True)
    description: Mapped[str | None] = mapped_column(String(500))
    row_count: Mapped[int | None] = mapped_column(BigInteger)
    size_bytes: Mapped[int | None] = mapped_column(BigInteger)
    last_scan_time: Mapped[str | None] = mapped_column(String(50))


class Column(Base, TimestampMixin):
    """列元数据"""
    __tablename__ = "columns"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    table_id: Mapped[int] = mapped_column(ForeignKey("tables.id"), nullable=False)
    name: Mapped[str] = mapped_column(String(100), nullable=False, index=True)
    data_type: Mapped[str] = mapped_column(String(50), nullable=False)
    is_nullable: Mapped[bool] = mapped_column(default=True)
    default_value: Mapped[str | None] = mapped_column(String(200))
    description: Mapped[str | None] = mapped_column(String(500))
    max_length: Mapped[int | None] = mapped_column(Integer)
    # 统计信息
    null_ratio: Mapped[float | None] = mapped_column()  # 空值率
    unique_count: Mapped[int | None] = mapped_column(BigInteger)  # 唯一值数量
    sample_values: Mapped[list | None] = mapped_column(JSON)  # 采样值
```

- [ ] **Step 6: 创建质量检测模型**

创建 `backend/models/quality.py`:

```python
from enum import Enum
from sqlalchemy import ForeignKey, JSON, String, Integer, Float, Text
from sqlalchemy.orm import Mapped, mapped_column

from backend.models.base import Base, TimestampMixin


class TaskStatus(str, Enum):
    """任务状态"""
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"


class QualityTask(Base, TimestampMixin):
    """质量检测任务"""
    __tablename__ = "quality_tasks"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    name: Mapped[str] = mapped_column(String(200), nullable=False)
    target_type: Mapped[str] = mapped_column(String(20), nullable=False)  # datasource, database, table
    target_id: Mapped[int] = mapped_column(Integer, nullable=False)
    rule_config: Mapped[dict] = mapped_column(JSON, nullable=False)
    status: Mapped[TaskStatus] = mapped_column(
        String(20),
        default=TaskStatus.PENDING,
        nullable=False
    )
    progress: Mapped[float] = mapped_column(Float, default=0.0)
    error_message: Mapped[str | None] = mapped_column(Text)
    started_at: Mapped[str | None] = mapped_column(String(50))
    completed_at: Mapped[str | None] = mapped_column(String(50))


class QualityIssue(Base, TimestampMixin):
    """质量问题"""
    __tablename__ = "quality_issues"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    task_id: Mapped[int] = mapped_column(ForeignKey("quality_tasks.id"), nullable=False)
    table_id: Mapped[int] = mapped_column(ForeignKey("tables.id"), nullable=False)
    column_id: Mapped[int | None] = mapped_column(ForeignKey("columns.id"))
    issue_type: Mapped[str] = mapped_column(String(50), nullable=False)  # null_ratio, duplicate, etc.
    severity: Mapped[str] = mapped_column(String(20), nullable=False)  # critical, high, medium, low
    details: Mapped[dict] = mapped_column(JSON, nullable=False)  # 问题详情
    row_count: Mapped[int] = mapped_column(Integer, default=0)  # 问题行数
```

- [ ] **Step 7: 创建敏感识别模型**

创建 `backend/models/sensitive.py`:

```python
from enum import Enum
from sqlalchemy import ForeignKey, JSON, String, Integer, Float
from sqlalchemy.orm import Mapped, mapped_column

from backend.models.base import Base, TimestampMixin
from backend.models.quality import TaskStatus


class SensitiveLevel(str, Enum):
    """敏感级别"""
    L1_PUBLIC = "L1"  # 公开
    L2_INTERNAL = "L2"  # 内部
    L3_SENSITIVE = "L3"  # 敏感
    L4_CONFIDENTIAL = "L4"  # 机密


class SensitiveType(str, Enum):
    """敏感数据类型"""
    ID_CARD = "id_card"  # 身份证
    PHONE = "phone"  # 手机号
    EMAIL = "email"  # 邮箱
    BANK_CARD = "bank_card"  # 银行卡
    PASSPORT = "passport"  # 护照
    LICENSE = "license"  # 驾照
    WECHAT = "wechat"  # 微信号
    QQ = "qq"  # QQ号
    FINANCIAL = "financial"  # 财务数据
    HEALTH = "health"  # 健康数据
    OTHER = "other"  # 其他


class SensitiveTask(Base, TimestampMixin):
    """敏感识别任务"""
    __tablename__ = "sensitive_tasks"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    name: Mapped[str] = mapped_column(String(200), nullable=False)
    target_type: Mapped[str] = mapped_column(String(20), nullable=False)
    target_id: Mapped[int] = mapped_column(Integer, nullable=False)
    use_llm: Mapped[bool] = mapped_column(default=False)
    status: Mapped[TaskStatus] = mapped_column(
        String(20),
        default=TaskStatus.PENDING,
        nullable=False
    )
    progress: Mapped[float] = mapped_column(Float, default=0.0)
    error_message: Mapped[str | None] = mapped_column(String(1000))
    started_at: Mapped[str | None] = mapped_column(String(50))
    completed_at: Mapped[str | None] = mapped_column(String(50))


class SensitiveField(Base, TimestampMixin):
    """敏感字段"""
    __tablename__ = "sensitive_fields"

    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)
    task_id: Mapped[int] = mapped_column(ForeignKey("sensitive_tasks.id"), nullable=False)
    column_id: Mapped[int] = mapped_column(ForeignKey("columns.id"), nullable=False)
    sensitive_type: Mapped[SensitiveType] = mapped_column(String(50), nullable=False)
    level: Mapped[SensitiveLevel] = mapped_column(String(10), nullable=False)
    confidence: Mapped[float] = mapped_column(Float, nullable=False)  # 置信度 0-1
    match_method: Mapped[str] = mapped_column(String(50))  # field_name, regex, llm
    sample_values: Mapped[list | None] = mapped_column(JSON)  # 匹配到的示例值
```

- [ ] **Step 8: 更新models的__init__.py**

更新 `backend/models/__init__.py`:

```python
from backend.models.base import Base, TimestampMixin
from backend.models.datasource import DataSource, DataSourceStatus
from backend.models.metadata import Database, Table, Column
from backend.models.quality import QualityTask, QualityIssue, TaskStatus
from backend.models.sensitive import SensitiveTask, SensitiveField, SensitiveLevel, SensitiveType

__all__ = [
    "Base",
    "TimestampMixin",
    "DataSource",
    "DataSourceStatus",
    "Database",
    "Table",
    "Column",
    "QualityTask",
    "QualityIssue",
    "TaskStatus",
    "SensitiveTask",
    "SensitiveField",
    "SensitiveLevel",
    "SensitiveType",
]
```

- [ ] **Step 9: 创建加密工具**

创建 `backend/utils/security.py`:

```python
from cryptography.fernet import Fernet
from backend.config import settings


def get_cipher() -> Fernet:
    """获取加密器"""
    key = settings.SECRET_KEY.encode()[:32].ljust(32, b'=')
    return Fernet(Fernet.generate_key())  # 生产环境应使用固定密钥


def encrypt_password(password: str) -> str:
    """加密密码"""
    cipher = get_cipher()
    return cipher.encrypt(password.encode()).decode()


def decrypt_password(encrypted: str) -> str:
    """解密密码"""
    cipher = get_cipher()
    return cipher.decrypt(encrypted.encode()).decode()
```

- [ ] **Step 10: 运行测试验证通过**

```bash
pytest tests/test_models/test_datasource.py -v
```

Expected: PASS

- [ ] **Step 11: 提交**

```bash
git add backend/models/ tests/test_models/ backend/utils/security.py
git commit -m "feat: 添加数据库模型"
```

### Task 5: 数据库迁移配置

**Files:**
- Create: `alembic.ini`
- Create: `alembic/env.py`
- Create: `alembic/script.py.mako`
- Create: `alembic/versions/001_init.py`

- [ ] **Step 1: 创建alembic配置**

创建 `alembic.ini`:

```ini
[alembic]
script_location = alembic
prepend_sys_path = .

# database url
sqlalchemy.url = postgresql://postgres:password@localhost:5432/data_governance

[post_write_hooks]

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

- [ ] **Step 2: 创建alembic env.py**

创建 `alembic/env.py`:

```python
from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context
import sys
from pathlib import Path

# 添加项目路径
sys.path.append(str(Path(__file__).resolve().parents[1]))

from backend.config import settings
from backend.models.base import Base

# 导入所有模型
from backend.models import (
    DataSource, Database, Table, Column,
    QualityTask, QualityIssue, SensitiveTask, SensitiveField
)

# this is the Alembic Config object
config = context.config

# 从settings获取数据库URL
config.set_main_option("sqlalchemy.url", settings.DATABASE_URL)

# Interpret the config file for Python logging.
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# add your model's MetaData object here
target_metadata = Base.metadata


def run_migrations_offline() -> None:
    """Run migrations in 'offline' mode."""
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """Run migrations in 'online' mode."""
    connectable = engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata
        )

        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

- [ ] **Step 3: 创建script.py.mako**

创建 `alembic/script.py.mako`:

```mako
"""${message}

Revision ID: ${up_revision}
Revises: ${down_revision | comma,n}
Create Date: ${create_date}

"""
from alembic import op
import sqlalchemy as sa
${imports if imports else ""}

# revision identifiers, used by Alembic.
revision = ${repr(up_revision)}
down_revision = ${repr(down_revision)}
branch_labels = ${repr(branch_labels)}
depends_on = ${repr(depends_on)}


def upgrade() -> None:
    ${upgrades if upgrades else "pass"}


def downgrade() -> None:
    ${downgrades if downgrades else "pass"}
```

- [ ] **Step 4: 创建初始迁移**

创建 `alembic/versions/001_init.py`:

```python
"""初始化数据库

Revision ID: 001
Revises:
Create Date: 2026-05-22

"""
from alembic import op
import sqlalchemy as sa


# revision identifiers, used by Alembic.
revision = '001'
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    # 创建数据源表
    op.create_table(
        'datasources',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('name', sa.String(length=100), nullable=False),
        sa.Column('type', sa.String(length=50), nullable=False),
        sa.Column('connection_config', sa.JSON(), nullable=False),
        sa.Column('status', sa.String(length=20), nullable=False),
        sa.Column('description', sa.String(length=500), nullable=True),
        sa.Column('last_scan_time', sa.String(length=50), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_datasources_id'), 'datasources', ['id'])
    op.create_index(op.f('ix_datasources_name'), 'datasources', ['name'])

    # 创建数据库元数据表
    op.create_table(
        'databases',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('datasource_id', sa.Integer(), nullable=False),
        sa.Column('name', sa.String(length=100), nullable=False),
        sa.Column('description', sa.String(length=500), nullable=True),
        sa.Column('metadata', sa.JSON(), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.ForeignKeyConstraint(['datasource_id'], ['datasources.id']),
        sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_databases_id'), 'databases', ['id'])
    op.create_index(op.f('ix_databases_name'), 'databases', ['name'])

    # 创建表元数据表
    op.create_table(
        'tables',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('database_id', sa.Integer(), nullable=False),
        sa.Column('name', sa.String(length=100), nullable=False),
        sa.Column('description', sa.String(length=500), nullable=True),
        sa.Column('row_count', sa.BigInteger(), nullable=True),
        sa.Column('size_bytes', sa.BigInteger(), nullable=True),
        sa.Column('last_scan_time', sa.String(length=50), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.ForeignKeyConstraint(['database_id'], ['databases.id']),
        sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_tables_id'), 'tables', ['id'])
    op.create_index(op.f('ix_tables_name'), 'tables', ['name'])

    # 创建列元数据表
    op.create_table(
        'columns',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('table_id', sa.Integer(), nullable=False),
        sa.Column('name', sa.String(length=100), nullable=False),
        sa.Column('data_type', sa.String(length=50), nullable=False),
        sa.Column('is_nullable', sa.Boolean(), nullable=True),
        sa.Column('default_value', sa.String(length=200), nullable=True),
        sa.Column('description', sa.String(length=500), nullable=True),
        sa.Column('max_length', sa.Integer(), nullable=True),
        sa.Column('null_ratio', sa.Float(), nullable=True),
        sa.Column('unique_count', sa.BigInteger(), nullable=True),
        sa.Column('sample_values', sa.JSON(), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.ForeignKeyConstraint(['table_id'], ['tables.id']),
        sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_columns_id'), 'columns', ['id'])
    op.create_index(op.f('ix_columns_name'), 'columns', ['name'])

    # 创建质量检测任务表
    op.create_table(
        'quality_tasks',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('name', sa.String(length=200), nullable=False),
        sa.Column('target_type', sa.String(length=20), nullable=False),
        sa.Column('target_id', sa.Integer(), nullable=False),
        sa.Column('rule_config', sa.JSON(), nullable=False),
        sa.Column('status', sa.String(length=20), nullable=False),
        sa.Column('progress', sa.Float(), nullable=True),
        sa.Column('error_message', sa.Text(), nullable=True),
        sa.Column('started_at', sa.String(length=50), nullable=True),
        sa.Column('completed_at', sa.String(length=50), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text='now()'), nullable=False),
        sa.PrimaryKeyConstraint('id')
    )

    # 创建质量问题表
    op.create_table(
        'quality_issues',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('task_id', sa.Integer(), nullable=False),
        sa.Column('table_id', sa.Integer(), nullable=False),
        sa.Column('column_id', sa.Integer(), nullable=True),
        sa.Column('issue_type', sa.String(length=50), nullable=False),
        sa.Column('severity', sa.String(length=20), nullable=False),
        sa.Column('details', sa.JSON(), nullable=False),
        sa.Column('row_count', sa.Integer(), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.ForeignKeyConstraint(['column_id'], ['columns.id']),
        sa.ForeignKeyConstraint(['table_id'], ['tables.id']),
        sa.ForeignKeyConstraint(['task_id'], ['quality_tasks.id']),
        sa.PrimaryKeyConstraint('id')
    )

    # 创建敏感识别任务表
    op.create_table(
        'sensitive_tasks',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('name', sa.String(length=200), nullable=False),
        sa.Column('target_type', sa.String(length=20), nullable=False),
        sa.Column('target_id', sa.Integer(), nullable=False),
        sa.Column('use_llm', sa.Boolean(), nullable=True),
        sa.Column('status', sa.String(length=20), nullable=False),
        sa.Column('progress', sa.Float(), nullable=True),
        sa.Column('error_message', sa.String(length=1000), nullable=True),
        sa.Column('started_at', sa.String(length=50), nullable=True),
        sa.Column('completed_at', sa.String(length=50), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.PrimaryKeyConstraint('id')
    )

    # 创建敏感字段表
    op.create_table(
        'sensitive_fields',
        sa.Column('id', sa.Integer(), autoincrement=True, nullable=False),
        sa.Column('task_id', sa.Integer(), nullable=False),
        sa.Column('column_id', sa.Integer(), nullable=False),
        sa.Column('sensitive_type', sa.String(length=50), nullable=False),
        sa.Column('level', sa.String(length=10), nullable=False),
        sa.Column('confidence', sa.Float(), nullable=False),
        sa.Column('match_method', sa.String(length=50), nullable=True),
        sa.Column('sample_values', sa.JSON(), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.text('now()'), nullable=False),
        sa.ForeignKeyConstraint(['column_id'], ['columns.id']),
        sa.ForeignKeyConstraint(['task_id'], ['sensitive_tasks.id']),
        sa.PrimaryKeyConstraint('id')
    )


def downgrade() -> None:
    op.drop_table('sensitive_fields')
    op.drop_table('sensitive_tasks')
    op.drop_table('quality_issues')
    op.drop_table('quality_tasks')
    op.drop_table('columns')
    op.drop_table('tables')
    op.drop_table('databases')
    op.drop_table('datasources')
```

- [ ] **Step 5: 提交**

```bash
git add alembic.ini alembic/
git commit -m "feat: 添加数据库迁移配置"
```

---

## 阶段二：数据源适配器

### Task 6: 数据源适配器基类

**Files:**
- Create: `backend/core/datasource/base.py`
- Create: `tests/test_datasource/test_base.py`

- [ ] **Step 1: 编写适配器基类测试**

创建 `tests/test_datasource/test_base.py`:

```python
import pytest
from backend.core.datasource.base import DataSourceAdapter, TableInfo, ColumnInfo


def test_datasource_adapter_is_abstract():
    """测试基类是抽象类，不能直接实例化"""
    with pytest.raises(TypeError):
        DataSourceAdapter()


def test_table_info():
    """测试表信息类"""
    table_info = TableInfo(
        name="users",
        description="用户表",
        row_count=1000,
        size_bytes=102400
    )

    assert table_info.name == "users"
    assert table_info.description == "用户表"
    assert table_info.row_count == 1000
    assert table_info.size_bytes == 102400


def test_column_info():
    """测试列信息类"""
    column_info = ColumnInfo(
        name="id",
        data_type="INTEGER",
        is_nullable=False,
        max_length=11,
        description="主键ID"
    )

    assert column_info.name == "id"
    assert column_info.data_type == "INTEGER"
    assert column_info.is_nullable is False
    assert column_info.max_length == 11
    assert column_info.description == "主键ID"
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_datasource/test_base.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现适配器基类**

创建 `backend/core/datasource/base.py`:

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import List, Optional
import pandas as pd


@dataclass
class ColumnInfo:
    """列信息"""
    name: str
    data_type: str
    is_nullable: bool
    max_length: Optional[int] = None
    default_value: Optional[str] = None
    description: Optional[str] = None


@dataclass
class TableInfo:
    """表信息"""
    name: str
    row_count: Optional[int] = None
    size_bytes: Optional[int] = None
    description: Optional[str] = None
    create_time: Optional[str] = None
    update_time: Optional[str] = None


class DataSourceAdapter(ABC):
    """数据源适配器基类"""

    def __init__(self, config: dict):
        """
        初始化适配器

        Args:
            config: 连接配置
        """
        self.config = config
        self._connection = None

    @abstractmethod
    def connect(self) -> bool:
        """
        建立数据库连接

        Returns:
            连接是否成功
        """
        pass

    @abstractmethod
    def disconnect(self) -> None:
        """断开数据库连接"""
        pass

    @abstractmethod
    def test_connection(self) -> bool:
        """
        测试连接是否可用

        Returns:
            连接是否可用
        """
        pass

    @abstractmethod
    def get_databases(self) -> List[str]:
        """
        获取所有数据库名称

        Returns:
            数据库名称列表
        """
        pass

    @abstractmethod
    def get_tables(self, database: str) -> List[TableInfo]:
        """
        获取指定数据库的所有表

        Args:
            database: 数据库名称

        Returns:
            表信息列表
        """
        pass

    @abstractmethod
    def get_columns(self, database: str, table: str) -> List[ColumnInfo]:
        """
        获取指定表的所有列

        Args:
            database: 数据库名称
            table: 表名

        Returns:
            列信息列表
        """
        pass

    @abstractmethod
    def sample_data(
        self,
        database: str,
        table: str,
        limit: int = 1000
    ) -> pd.DataFrame:
        """
        采样表数据

        Args:
            database: 数据库名称
            table: 表名
            limit: 采样数量

        Returns:
            采样数据DataFrame
        """
        pass

    @abstractmethod
    def get_table_row_count(self, database: str, table: str) -> Optional[int]:
        """
        获取表的行数

        Args:
            database: 数据库名称
            table: 表名

        Returns:
            行数，如果无法获取返回None
        """
        pass

    @abstractmethod
    def execute_query(self, database: str, query: str) -> pd.DataFrame:
        """
        执行查询

        Args:
            database: 数据库名称
            query: SQL查询语句

        Returns:
            查询结果DataFrame
        """
        pass

    def __enter__(self):
        """上下文管理器入口"""
        self.connect()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        """上下文管理器出口"""
        self.disconnect()
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_datasource/test_base.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/core/datasource/base.py tests/test_datasource/test_base.py
git commit -m "feat: 添加数据源适配器基类"
```

### Task 7: MySQL适配器

**Files:**
- Create: `backend/core/datasource/mysql.py`
- Create: `tests/test_datasource/test_mysql.py`

- [ ] **Step 1: 编写MySQL适配器测试**

创建 `tests/test_datasource/test_mysql.py`:

```python
import pytest
from pandas import DataFrame
from backend.core.datasource.mysql import MySQLAdapter


@pytest.fixture
def mysql_config():
    """MySQL测试配置"""
    return {
        "host": "localhost",
        "port": 3306,
        "user": "root",
        "password": "password",
        "database": "test_db"
    }


def test_mysql_adapter_connect_failure(mysql_config):
    """测试MySQL连接失败时的处理"""
    adapter = MySQLAdapter(mysql_config)

    # 使用错误的密码，连接应该失败
    adapter.config["password"] = "wrong_password"
    result = adapter.connect()

    assert result is False
    assert adapter._connection is None


@pytest.mark.integration
def test_mysql_adapter_get_tables(mysql_config):
    """测试获取MySQL表列表"""
    adapter = MySQLAdapter(mysql_config)

    if not adapter.connect():
        pytest.skip("无法连接到MySQL测试数据库")

    try:
        tables = adapter.get_tables("test_db")
        assert isinstance(tables, list)
    finally:
        adapter.disconnect()


@pytest.mark.integration
def test_mysql_adapter_sample_data(mysql_config):
    """测试采样数据"""
    adapter = MySQLAdapter(mysql_config)

    if not adapter.connect():
        pytest.skip("无法连接到MySQL测试数据库")

    try:
        df = adapter.sample_data("test_db", "test_table", limit=10)
        assert isinstance(df, DataFrame)
        assert len(df) <= 10
    finally:
        adapter.disconnect()
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_datasource/test_mysql.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现MySQL适配器**

创建 `backend/core/datasource/mysql.py`:

```python
import pandas as pd
import pymysql
from typing import List, Optional
from backend.core.datasource.base import (
    DataSourceAdapter,
    TableInfo,
    ColumnInfo
)


class MySQLAdapter(DataSourceAdapter):
    """MySQL数据源适配器"""

    def connect(self) -> bool:
        """建立MySQL连接"""
        try:
            self._connection = pymysql.connect(
                host=self.config.get("host", "localhost"),
                port=self.config.get("port", 3306),
                user=self.config.get("user"),
                password=self.config.get("password"),
                database=self.config.get("database"),
                charset="utf8mb4",
                connect_timeout=30
            )
            return True
        except Exception as e:
            print(f"MySQL连接失败: {e}")
            self._connection = None
            return False

    def disconnect(self) -> None:
        """断开MySQL连接"""
        if self._connection:
            self._connection.close()
            self._connection = None

    def test_connection(self) -> bool:
        """测试连接是否可用"""
        if not self._connection:
            return False

        try:
            with self._connection.cursor() as cursor:
                cursor.execute("SELECT 1")
                return cursor.fetchone()[0] == 1
        except Exception:
            return False

    def get_databases(self) -> List[str]:
        """获取所有数据库名称"""
        if not self._connection:
            return []

        try:
            with self._connection.cursor() as cursor:
                cursor.execute("SHOW DATABASES")
                return [row[0] for row in cursor.fetchall()
                        if row[0] not in ('information_schema', 'performance_schema',
                                          'mysql', 'sys')]
        except Exception as e:
            print(f"获取数据库列表失败: {e}")
            return []

    def get_tables(self, database: str) -> List[TableInfo]:
        """获取指定数据库的所有表"""
        if not self._connection:
            return []

        try:
            # 切换数据库
            with self._connection.cursor() as cursor:
                cursor.execute(f"USE `{database}`")

                # 获取表列表
                cursor.execute("SHOW TABLES")
                tables = [row[0] for row in cursor.fetchall()]

                table_infos = []
                for table in tables:
                    # 获取表信息
                    cursor.execute(
                        f"SELECT TABLE_ROWS, DATA_LENGTH, TABLE_COMMENT "
                        f"FROM information_schema.TABLES "
                        f"WHERE TABLE_SCHEMA = %s AND TABLE_NAME = %s",
                        (database, table)
                    )
                    result = cursor.fetchone()

                    if result:
                        table_infos.append(TableInfo(
                            name=table,
                            row_count=result[0] or 0,
                            size_bytes=result[1] or 0,
                            description=result[2] or None
                        ))

                return table_infos
        except Exception as e:
            print(f"获取表列表失败: {e}")
            return []

    def get_columns(self, database: str, table: str) -> List[ColumnInfo]:
        """获取指定表的所有列"""
        if not self._connection:
            return []

        try:
            with self._connection.cursor() as cursor:
                cursor.execute(f"USE `{database}`")
                cursor.execute(f"DESCRIBE `{table}`")

                columns = []
                for row in cursor.fetchall():
                    field_name = row[0]
                    field_type = row[1]
                    is_nullable = row[2] == "YES"
                    default_value = row[4]

                    # 解析类型和长度
                    data_type = field_type.upper()
                    max_length = None

                    if "(" in data_type:
                        type_part, length_part = data_type.split("(", 1)
                        data_type = type_part
                        if ")" in length_part:
                            length_str = length_part.split(")")[0]
                            try:
                                max_length = int(length_str)
                            except ValueError:
                                pass

                    columns.append(ColumnInfo(
                        name=field_name,
                        data_type=data_type,
                        is_nullable=is_nullable,
                        max_length=max_length,
                        default_value=default_value
                    ))

                return columns
        except Exception as e:
            print(f"获取列信息失败: {e}")
            return []

    def sample_data(
        self,
        database: str,
        table: str,
        limit: int = 1000
    ) -> pd.DataFrame:
        """采样表数据"""
        if not self._connection:
            return pd.DataFrame()

        try:
            query = f"SELECT * FROM `{database}`.`{table}` LIMIT {limit}"
            return pd.read_sql(query, self._connection)
        except Exception as e:
            print(f"采样数据失败: {e}")
            return pd.DataFrame()

    def get_table_row_count(self, database: str, table: str) -> Optional[int]:
        """获取表的行数"""
        if not self._connection:
            return None

        try:
            with self._connection.cursor() as cursor:
                cursor.execute(
                    f"SELECT TABLE_ROWS FROM information_schema.TABLES "
                    f"WHERE TABLE_SCHEMA = %s AND TABLE_NAME = %s",
                    (database, table)
                )
                result = cursor.fetchone()
                return result[0] if result else None
        except Exception:
            return None

    def execute_query(self, database: str, query: str) -> pd.DataFrame:
        """执行查询"""
        if not self._connection:
            return pd.DataFrame()

        try:
            return pd.read_sql(query, self._connection)
        except Exception as e:
            print(f"执行查询失败: {e}")
            return pd.DataFrame()
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_datasource/test_mysql.py -v
```

Expected: PASS (连接失败测试通过，集成测试被跳过)

- [ ] **Step 5: 提交**

```bash
git add backend/core/datasource/mysql.py tests/test_datasource/test_mysql.py
git commit -m "feat: 添加MySQL数据源适配器"
```

### Task 8: PostgreSQL适配器

**Files:**
- Create: `backend/core/datasource/postgres.py`
- Create: `tests/test_datasource/test_postgres.py`

- [ ] **Step 1: 编写PostgreSQL适配器测试**

创建 `tests/test_datasource/test_postgres.py`:

```python
import pytest
from pandas import DataFrame
from backend.core.datasource.postgres import PostgreSQLAdapter


@pytest.fixture
def postgres_config():
    """PostgreSQL测试配置"""
    return {
        "host": "localhost",
        "port": 5432,
        "user": "postgres",
        "password": "password",
        "database": "test_db"
    }


def test_postgres_adapter_connect_failure(postgres_config):
    """测试PostgreSQL连接失败时的处理"""
    adapter = PostgreSQLAdapter(postgres_config)

    adapter.config["password"] = "wrong_password"
    result = adapter.connect()

    assert result is False
    assert adapter._connection is None


@pytest.mark.integration
def test_postgres_adapter_get_tables(postgres_config):
    """测试获取PostgreSQL表列表"""
    adapter = PostgreSQLAdapter(postgres_config)

    if not adapter.connect():
        pytest.skip("无法连接到PostgreSQL测试数据库")

    try:
        tables = adapter.get_tables("public")
        assert isinstance(tables, list)
    finally:
        adapter.disconnect()


@pytest.mark.integration
def test_postgres_adapter_sample_data(postgres_config):
    """测试采样数据"""
    adapter = PostgreSQLAdapter(postgres_config)

    if not adapter.connect():
        pytest.skip("无法连接到PostgreSQL测试数据库")

    try:
        df = adapter.sample_data("public", "test_table", limit=10)
        assert isinstance(df, DataFrame)
        assert len(df) <= 10
    finally:
        adapter.disconnect()
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_datasource/test_postgres.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现PostgreSQL适配器**

创建 `backend/core/datasource/postgres.py`:

```python
import pandas as pd
import psycopg2
from typing import List, Optional
from backend.core.datasource.base import (
    DataSourceAdapter,
    TableInfo,
    ColumnInfo
)


class PostgreSQLAdapter(DataSourceAdapter):
    """PostgreSQL数据源适配器"""

    def connect(self) -> bool:
        """建立PostgreSQL连接"""
        try:
            self._connection = psycopg2.connect(
                host=self.config.get("host", "localhost"),
                port=self.config.get("port", 5432),
                user=self.config.get("user"),
                password=self.config.get("password"),
                database=self.config.get("database"),
                connect_timeout=30
            )
            return True
        except Exception as e:
            print(f"PostgreSQL连接失败: {e}")
            self._connection = None
            return False

    def disconnect(self) -> None:
        """断开PostgreSQL连接"""
        if self._connection:
            self._connection.close()
            self._connection = None

    def test_connection(self) -> bool:
        """测试连接是否可用"""
        if not self._connection:
            return False

        try:
            with self._connection.cursor() as cursor:
                cursor.execute("SELECT 1")
                return cursor.fetchone()[0] == 1
        except Exception:
            return False

    def get_databases(self) -> List[str]:
        """获取所有数据库名称"""
        if not self._connection:
            return []

        try:
            with self._connection.cursor() as cursor:
                cursor.execute("""
                    SELECT datname FROM pg_database
                    WHERE datistemplate = false
                    AND datname != 'postgres'
                    ORDER BY datname
                """)
                return [row[0] for row in cursor.fetchall()]
        except Exception as e:
            print(f"获取数据库列表失败: {e}")
            return []

    def get_tables(self, database: str) -> List[TableInfo]:
        """获取指定schema的所有表"""
        if not self._connection:
            return []

        try:
            with self._connection.cursor() as cursor:
                # PostgreSQL使用schema而非database
                cursor.execute("""
                    SELECT
                        table_name,
                        pg_stat_user_tables.n_tup_ins + pg_stat_user_tables.n_tup_upd AS row_count,
                        pg_total_relation_size(quote_ident(table_schema)||'.'||quote_ident(table_name)) AS size_bytes,
                        obj_description((quote_ident(table_schema)||'.'||quote_ident(table_name))::regclass, 'pg_class') as description
                    FROM information_schema.tables
                    LEFT JOIN pg_stat_user_tables
                        ON information_schema.tables.table_name = pg_stat_user_tables.relname
                    WHERE table_schema = %s
                    AND table_type = 'BASE TABLE'
                    ORDER BY table_name
                """, (database,))  # 这里database实际上是schema名称

                table_infos = []
                for row in cursor.fetchall():
                    table_infos.append(TableInfo(
                        name=row[0],
                        row_count=row[1],
                        size_bytes=row[2],
                        description=row[3]
                    ))

                return table_infos
        except Exception as e:
            print(f"获取表列表失败: {e}")
            return []

    def get_columns(self, database: str, table: str) -> List[ColumnInfo]:
        """获取指定表的所有列"""
        if not self._connection:
            return []

        try:
            with self._connection.cursor() as cursor:
                cursor.execute("""
                    SELECT
                        column_name,
                        data_type,
                        is_nullable,
                        column_default,
                        character_maximum_length,
                        col_description((%s || '.' || %s)::regclass::oid, ordinal_position)
                    FROM information_schema.columns
                    WHERE table_schema = %s AND table_name = %s
                    ORDER BY ordinal_position
                """, (database, table, database, table))

                columns = []
                for row in cursor.fetchall():
                    columns.append(ColumnInfo(
                        name=row[0],
                        data_type=row[1].upper(),
                        is_nullable=row[2] == "YES",
                        default_value=row[3],
                        max_length=row[4],
                        description=row[5]
                    ))

                return columns
        except Exception as e:
            print(f"获取列信息失败: {e}")
            return []

    def sample_data(
        self,
        database: str,
        table: str,
        limit: int = 1000
    ) -> pd.DataFrame:
        """采样表数据"""
        if not self._connection:
            return pd.DataFrame()

        try:
            query = f'SELECT * FROM "{database}"."{table}" LIMIT {limit}'
            return pd.read_sql(query, self._connection)
        except Exception as e:
            print(f"采样数据失败: {e}")
            return pd.DataFrame()

    def get_table_row_count(self, database: str, table: str) -> Optional[int]:
        """获取表的行数"""
        if not self._connection:
            return None

        try:
            with self._connection.cursor() as cursor:
                cursor.execute("""
                    SELECT n_live_tup
                    FROM pg_stat_user_tables
                    WHERE schemaname = %s AND relname = %s
                """, (database, table))
                result = cursor.fetchone()
                return result[0] if result else None
        except Exception:
            return None

    def execute_query(self, database: str, query: str) -> pd.DataFrame:
        """执行查询"""
        if not self._connection:
            return pd.DataFrame()

        try:
            return pd.read_sql(query, self._connection)
        except Exception as e:
            print(f"执行查询失败: {e}")
            return pd.DataFrame()
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_datasource/test_postgres.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/core/datasource/postgres.py tests/test_datasource/test_postgres.py
git commit -m "feat: 添加PostgreSQL数据源适配器"
```

### Task 9: 适配器工厂

**Files:**
- Create: `backend/core/datasource/factory.py`
- Create: `tests/test_datasource/test_factory.py`

- [ ] **Step 1: 编写适配器工厂测试**

创建 `tests/test_datasource/test_factory.py`:

```python
import pytest
from backend.core.datasource.factory import DataSourceAdapterFactory, get_adapter
from backend.core.datasource.mysql import MySQLAdapter
from backend.core.datasource.postgres import PostgreSQLAdapter


def test_factory_create_mysql_adapter():
    """测试创建MySQL适配器"""
    config = {
        "type": "mysql",
        "host": "localhost",
        "port": 3306,
        "user": "root",
        "password": "password"
    }

    adapter = DataSourceAdapterFactory.create(config)
    assert isinstance(adapter, MySQLAdapter)
    assert adapter.config == config


def test_factory_create_postgres_adapter():
    """测试创建PostgreSQL适配器"""
    config = {
        "type": "postgresql",
        "host": "localhost",
        "port": 5432,
        "user": "postgres",
        "password": "password"
    }

    adapter = DataSourceAdapterFactory.create(config)
    assert isinstance(adapter, PostgreSQLAdapter)


def test_factory_unsupported_type():
    """测试不支持的数据库类型"""
    config = {
        "type": "unsupported_db",
        "host": "localhost"
    }

    with pytest.raises(ValueError, match="不支持的数据源类型"):
        DataSourceAdapterFactory.create(config)


def test_get_adapter_function():
    """测试get_adapter便捷函数"""
    config = {
        "type": "mysql",
        "host": "localhost"
    }

    adapter = get_adapter(config)
    assert isinstance(adapter, MySQLAdapter)
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_datasource/test_factory.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现适配器工厂**

创建 `backend/core/datasource/factory.py`:

```python
from typing import Dict
from backend.core.datasource.base import DataSourceAdapter
from backend.core.datasource.mysql import MySQLAdapter
from backend.core.datasource.postgres import PostgreSQLAdapter


class DataSourceAdapterFactory:
    """数据源适配器工厂"""

    # 支持的适配器类型映射
    _adapters: Dict[str, type] = {
        "mysql": MySQLAdapter,
        "postgresql": PostgreSQLAdapter,
        "postgres": PostgreSQLAdapter,  # 别名
    }

    @classmethod
    def create(cls, config: dict) -> DataSourceAdapter:
        """
        创建数据源适配器实例

        Args:
            config: 配置字典，必须包含type字段

        Returns:
            数据源适配器实例

        Raises:
            ValueError: 不支持的数据源类型
        """
        ds_type = config.get("type", "").lower()

        if ds_type not in cls._adapters:
            raise ValueError(f"不支持的数据源类型: {ds_type}")

        adapter_class = cls._adapters[ds_type]
        return adapter_class(config)

    @classmethod
    def register_adapter(cls, ds_type: str, adapter_class: type) -> None:
        """
        注册新的适配器类型

        Args:
            ds_type: 数据源类型标识
            adapter_class: 适配器类
        """
        cls._adapters[ds_type.lower()] = adapter_class

    @classmethod
    def supported_types(cls) -> list:
        """获取支持的数据源类型列表"""
        return list(cls._adapters.keys())


def get_adapter(config: dict) -> DataSourceAdapter:
    """
    获取数据源适配器的便捷函数

    Args:
        config: 配置字典

    Returns:
        数据源适配器实例
    """
    return DataSourceAdapterFactory.create(config)
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_datasource/test_factory.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/core/datasource/factory.py tests/test_datasource/test_factory.py
git commit -m "feat: 添加数据源适配器工厂"
```

---

## 阶段三：Pydantic Schema定义

### Task 10: 数据源Schema

**Files:**
- Create: `backend/schemas/datasource.py`
- Create: `tests/test_schemas/test_datasource.py`

- [ ] **Step 1: 编写数据源Schema测试**

创建 `tests/test_schemas/test_datasource.py`:

```python
import pytest
from pydantic import ValidationError
from backend.schemas.datasource import (
    DataSourceCreate,
    DataSourceUpdate,
    DataSourceResponse,
    DataSourceTestRequest
)


def test_datasource_create_schema():
    """测试数据源创建Schema"""
    data = {
        "name": "测试MySQL",
        "type": "mysql",
        "connection_config": {
            "host": "localhost",
            "port": 3306,
            "database": "test",
            "username": "root",
            "password": "password"
        },
        "description": "测试数据源"
    }

    schema = DataSourceCreate(**data)
    assert schema.name == "测试MySQL"
    assert schema.type == "mysql"
    assert schema.connection_config["host"] == "localhost"
    assert schema.description == "测试数据源"


def test_datasource_create_missing_required_field():
    """测试缺少必填字段"""
    data = {
        "name": "测试",
        "type": "mysql"
        # 缺少connection_config
    }

    with pytest.raises(ValidationError):
        DataSourceCreate(**data)


def test_datasource_update_schema():
    """测试数据源更新Schema"""
    data = {
        "name": "更新后的名称",
        "description": "更新后的描述"
    }

    schema = DataSourceUpdate(**data)
    assert schema.name == "更新后的名称"
    assert schema.description == "更新后的描述"


def test_datasource_response_schema():
    """测试数据源响应Schema"""
    data = {
        "id": 1,
        "name": "测试MySQL",
        "type": "mysql",
        "connection_config": {"host": "localhost"},
        "status": "active",
        "description": "测试",
        "created_at": "2026-05-22T10:00:00Z"
    }

    schema = DataSourceResponse(**data)
    assert schema.id == 1
    assert schema.status == "active"


def test_datasource_test_request():
    """测试连接测试请求Schema"""
    data = {
        "type": "mysql",
        "connection_config": {
            "host": "localhost",
            "port": 3306,
            "database": "test"
        }
    }

    schema = DataSourceTestRequest(**data)
    assert schema.type == "mysql"
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_schemas/test_datasource.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现数据源Schema**

创建 `backend/schemas/datasource.py`:

```python
from datetime import datetime
from pydantic import BaseModel, Field, field_validator
from typing import Optional, Dict, Any


class DataSourceBase(BaseModel):
    """数据源基础Schema"""
    name: str = Field(..., min_length=1, max_length=100, description="数据源名称")
    type: str = Field(..., pattern="^(mysql|postgresql|postgres)$", description="数据源类型")
    description: Optional[str] = Field(None, max_length=500, description="描述")

    @field_validator('type')
    @classmethod
    def validate_type(cls, v: str) -> str:
        """验证数据源类型"""
        supported_types = ['mysql', 'postgresql', 'postgres']
        if v.lower() not in supported_types:
            raise ValueError(f"不支持的数据源类型，支持: {', '.join(supported_types)}")
        return v.lower()


class DataSourceConnectionConfig(BaseModel):
    """数据源连接配置"""
    host: str = Field(..., description="主机地址")
    port: int = Field(..., gt=0, le=65535, description="端口")
    database: Optional[str] = Field(None, description="数据库名称")
    username: Optional[str] = Field(None, description="用户名")
    password: Optional[str] = Field(None, description="密码")
    extra: Optional[Dict[str, Any]] = Field(None, description="额外配置")


class DataSourceCreate(DataSourceBase):
    """创建数据源Schema"""
    connection_config: Dict[str, Any] = Field(..., description="连接配置")


class DataSourceUpdate(BaseModel):
    """更新数据源Schema"""
    name: Optional[str] = Field(None, min_length=1, max_length=100)
    connection_config: Optional[Dict[str, Any]] = None
    description: Optional[str] = Field(None, max_length=500)


class DataSourceResponse(DataSourceBase):
    """数据源响应Schema"""
    id: int
    connection_config: Dict[str, Any]  # 不包含密码
    status: str
    last_scan_time: Optional[datetime] = None
    created_at: datetime
    updated_at: datetime

    class Config:
        from_attributes = True


class DataSourceTestRequest(BaseModel):
    """测试数据源连接请求"""
    type: str = Field(..., pattern="^(mysql|postgresql|postgres)$")
    connection_config: Dict[str, Any] = Field(..., description="连接配置")


class DataSourceTestResponse(BaseModel):
    """测试数据源连接响应"""
    success: bool = Field(..., description="连接是否成功")
    message: str = Field(..., description="响应消息")
    databases: Optional[list[str]] = Field(None, description="数据库列表")
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_schemas/test_datasource.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/schemas/datasource.py tests/test_schemas/test_datasource.py
git commit -m "feat: 添加数据源Schema"
```

### Task 11: 元数据Schema

**Files:**
- Create: `backend/schemas/metadata.py`

- [ ] **Step 1: 实现元数据Schema**

创建 `backend/schemas/metadata.py`:

```python
from datetime import datetime
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any


class ColumnInfoSchema(BaseModel):
    """列信息Schema"""
    id: Optional[int] = None
    name: str = Field(..., description="列名")
    data_type: str = Field(..., description="数据类型")
    is_nullable: bool = Field(default=True, description="是否可空")
    max_length: Optional[int] = Field(None, description="最大长度")
    default_value: Optional[str] = Field(None, description="默认值")
    description: Optional[str] = Field(None, description="描述")
    null_ratio: Optional[float] = Field(None, ge=0, le=1, description="空值率")
    unique_count: Optional[int] = Field(None, ge=0, description="唯一值数量")
    sample_values: Optional[List[str]] = Field(None, description="采样值")


class TableInfoSchema(BaseModel):
    """表信息Schema"""
    id: Optional[int] = None
    name: str = Field(..., description="表名")
    description: Optional[str] = Field(None, description="描述")
    row_count: Optional[int] = Field(None, ge=0, description="行数")
    size_bytes: Optional[int] = Field(None, ge=0, description="大小（字节）")
    size_formatted: Optional[str] = Field(None, description="格式化大小")
    last_scan_time: Optional[datetime] = Field(None, description="最后扫描时间")
    columns: Optional[List[ColumnInfoSchema]] = Field(default_factory=list, description="列列表")


class DatabaseInfoSchema(BaseModel):
    """数据库信息Schema"""
    id: Optional[int] = None
    name: str = Field(..., description="数据库名称")
    description: Optional[str] = Field(None, description="描述")
    metadata: Optional[Dict[str, Any]] = Field(None, description="元数据")
    table_count: Optional[int] = Field(None, ge=0, description="表数量")
    tables: Optional[List[TableInfoSchema]] = Field(default_factory=list, description="表列表")


class MetadataScanRequest(BaseModel):
    """元数据扫描请求"""
    datasource_id: int = Field(..., gt=0, description="数据源ID")
    databases: Optional[List[str]] = Field(None, description="指定扫描的数据库，为空则扫描全部")
    incremental: bool = Field(False, description="是否增量扫描")


class MetadataScanResponse(BaseModel):
    """元数据扫描响应"""
    task_id: int = Field(..., description="任务ID")
    status: str = Field(..., description="任务状态")
    message: str = Field(..., description="响应消息")


class MetadataQueryRequest(BaseModel):
    """元数据查询请求"""
    datasource_id: Optional[int] = Field(None, description="数据源ID")
    database_name: Optional[str] = Field(None, description="数据库名称")
    table_name: Optional[str] = Field(None, description="表名")
    column_name: Optional[str] = Field(None, description="列名")
    page: int = Field(1, ge=1, description="页码")
    page_size: int = Field(20, ge=1, le=100, description="每页数量")


class MetadataQueryResponse(BaseModel):
    """元数据查询响应"""
    total: int = Field(..., description="总数")
    page: int = Field(..., description="当前页")
    page_size: int = Field(..., description="每页数量")
    items: List[TableInfoSchema] = Field(..., description="表列表")
```

- [ ] **Step 2: 提交**

```bash
git add backend/schemas/metadata.py
git commit -m "feat: 添加元数据Schema"
```

### Task 12: 质量检测Schema

**Files:**
- Create: `backend/schemas/quality.py`

- [ ] **Step 1: 实现质量检测Schema**

创建 `backend/schemas/quality.py`:

```python
from datetime import datetime
from pydantic import BaseModel, Field, field_validator
from typing import Optional, List, Dict, Any, Literal


class QualityRuleSchema(BaseModel):
    """质量规则Schema"""
    rule_type: Literal["null_ratio", "value_range", "regex_pattern",
                       "duplicate_ratio", "foreign_key"] = Field(..., description="规则类型")
    column_name: Optional[str] = Field(None, description="列名")
    threshold: Optional[float] = Field(None, ge=0, le=1, description="阈值")
    min_value: Optional[float] = Field(None, description="最小值")
    max_value: Optional[float] = Field(None, description="最大值")
    pattern: Optional[str] = Field(None, description="正则表达式")
    ref_table: Optional[str] = Field(None, description="参照表")
    ref_column: Optional[str] = Field(None, description="参照列")


class QualityTaskCreate(BaseModel):
    """创建质量检测任务"""
    name: str = Field(..., min_length=1, max_length=200, description="任务名称")
    target_type: Literal["datasource", "database", "table"] = Field(..., description="目标类型")
    target_id: int = Field(..., gt=0, description="目标ID")
    rules: List[QualityRuleSchema] = Field(..., min_length=1, description="检测规则")


class QualityIssueSchema(BaseModel):
    """质量问题Schema"""
    id: int
    table_name: str = Field(..., description="表名")
    column_name: Optional[str] = Field(None, description="列名")
    issue_type: str = Field(..., description="问题类型")
    severity: Literal["critical", "high", "medium", "low"] = Field(..., description="严重程度")
    details: Dict[str, Any] = Field(..., description="问题详情")
    row_count: int = Field(..., ge=0, description="问题行数")


class QualityReportSchema(BaseModel):
    """质量报告Schema"""
    task_id: int
    task_name: str
    status: str
    total_score: float = Field(..., ge=0, le=100, description="总分")
    table_count: int = Field(..., ge=0, description="检测表数量")
    issue_count: int = Field(..., ge=0, description="问题总数")
    issues_by_severity: Dict[str, int] = Field(..., description="按严重程度统计")
    issues_by_type: Dict[str, int] = Field(..., description="按类型统计")
    issues: List[QualityIssueSchema] = Field(..., description="问题列表")


class QualityTaskResponse(BaseModel):
    """质量检测任务响应"""
    id: int
    name: str
    target_type: str
    target_id: int
    status: str
    progress: float
    error_message: Optional[str] = None
    created_at: datetime
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None
```

- [ ] **Step 2: 提交**

```bash
git add backend/schemas/quality.py
git commit -m "feat: 添加质量检测Schema"
```

### Task 13: 敏感识别Schema

**Files:**
- Create: `backend/schemas/sensitive.py`

- [ ] **Step 1: 实现敏感识别Schema**

创建 `backend/schemas/sensitive.py`:

```python
from datetime import datetime
from pydantic import BaseModel, Field
from typing import Optional, List, Dict, Any, Literal


class SensitiveLevelSchema(BaseModel):
    """敏感级别Schema"""
    level: Literal["L1", "L2", "L3", "L4"] = Field(..., description="敏感级别")
    name: str = Field(..., description="级别名称")
    description: str = Field(..., description="级别描述")


class SensitiveTypeSchema(BaseModel):
    """敏感类型Schema"""
    type: Literal["id_card", "phone", "email", "bank_card", "passport",
                  "license", "wechat", "qq", "financial", "health", "other"] = Field(..., description="敏感类型")
    name: str = Field(..., description="类型名称")
    description: str = Field(..., description="类型描述")


class SensitiveTaskCreate(BaseModel):
    """创建敏感识别任务"""
    name: str = Field(..., min_length=1, max_length=200, description="任务名称")
    target_type: Literal["datasource", "database", "table"] = Field(..., description="目标类型")
    target_id: int = Field(..., gt=0, description="目标ID")
    use_llm: bool = Field(False, description="是否使用LLM增强识别")


class SensitiveFieldSchema(BaseModel):
    """敏感字段Schema"""
    id: int
    table_name: str = Field(..., description="表名")
    column_name: str = Field(..., description="列名")
    sensitive_type: str = Field(..., description="敏感类型")
    level: str = Field(..., description="敏感级别")
    confidence: float = Field(..., ge=0, le=1, description="置信度")
    match_method: str = Field(..., description="匹配方式")
    sample_values: Optional[List[str]] = Field(None, description="示例值")


class SensitiveReportSchema(BaseModel):
    """敏感识别报告Schema"""
    task_id: int
    task_name: str
    status: str
    field_count: int = Field(..., ge=0, description="识别字段数量")
    sensitive_count: int = Field(..., ge=0, description="敏感字段数量")
    by_level: Dict[str, int] = Field(..., description="按级别统计")
    by_type: Dict[str, int] = Field(..., description="按类型统计")
    fields: List[SensitiveFieldSchema] = Field(..., description="敏感字段列表")


class SensitiveTaskResponse(BaseModel):
    """敏感识别任务响应"""
    id: int
    name: str
    target_type: str
    target_id: int
    use_llm: bool
    status: str
    progress: float
    error_message: Optional[str] = None
    created_at: datetime
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None
```

- [ ] **Step 2: 提交**

```bash
git add backend/schemas/sensitive.py
git commit -m "feat: 添加敏感识别Schema"
```

### Task 14: 任务Schema

**Files:**
- Create: `backend/schemas/task.py`

- [ ] **Step 1: 实现任务Schema**

创建 `backend/schemas/task.py`:

```python
from datetime import datetime
from pydantic import BaseModel, Field
from typing import Optional, List, Literal


class TaskStatusSchema(BaseModel):
    """任务状态Schema"""
    task_id: int
    task_type: Literal["metadata", "quality", "sensitive"] = Field(..., description="任务类型")
    status: Literal["pending", "running", "completed", "failed", "cancelled"] = Field(..., description="状态")
    progress: float = Field(..., ge=0, le=100, description="进度")
    message: Optional[str] = Field(None, description="消息")
    started_at: Optional[datetime] = None
    completed_at: Optional[datetime] = None


class TaskListResponse(BaseModel):
    """任务列表响应"""
    total: int = Field(..., ge=0, description="总数")
    page: int = Field(..., ge=1, description="当前页")
    page_size: int = Field(..., ge=1, le=100, description="每页数量")
    items: List[TaskStatusSchema] = Field(..., description="任务列表")


class TaskProgressUpdate(BaseModel):
    """任务进度更新"""
    task_id: int = Field(..., gt=0, description="任务ID")
    progress: float = Field(..., ge=0, le=100, description="进度")
    message: Optional[str] = Field(None, description="消息")
```

- [ ] **Step 2: 提交**

```bash
git add backend/schemas/task.py
git commit -m "feat: 添加任务Schema"
```

---

## 阶段四：元数据采集引擎

### Task 15: 元数据采集器

**Files:**
- Create: `backend/core/engine/metadata/collector.py`
- Create: `tests/test_metadata/test_collector.py`

- [ ] **Step 1: 编写元数据采集器测试**

创建 `tests/test_metadata/test_collector.py`:

```python
import pytest
from unittest.mock import Mock, patch
from backend.core.engine.metadata.collector import MetadataCollector
from backend.core.datasource.base import TableInfo, ColumnInfo


@pytest.fixture
def mock_adapter():
    """模拟数据源适配器"""
    adapter = Mock()
    adapter.get_databases.return_value = ["db1", "db2"]
    adapter.get_tables.return_value = [
        TableInfo(name="users", row_count=1000, size_bytes=10240),
        TableInfo(name="orders", row_count=5000, size_bytes=51200)
    ]
    adapter.get_columns.return_value = [
        ColumnInfo(name="id", data_type="INTEGER", is_nullable=False),
        ColumnInfo(name="name", data_type="VARCHAR", is_nullable=True, max_length=100)
    ]
    return adapter


def test_collector_collect_metadata(mock_adapter):
    """测试元数据采集"""
    collector = MetadataCollector(mock_adapter, datasource_id=1)

    result = collector.collect()

    assert result["databases"] == 2
    assert result["tables"] == 4
    assert result["columns"] == 8


def test_collector_with_database_filter(mock_adapter):
    """测试指定数据库过滤"""
    collector = MetadataCollector(mock_adapter, datasource_id=1)

    result = collector.collect(databases=["db1"])

    assert result["databases"] == 1
    assert result["tables"] == 2
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_metadata/test_collector.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现元数据采集器**

创建 `backend/core/engine/metadata/collector.py`:

```python
from typing import List, Dict, Any, Optional
from backend.core.datasource.base import DataSourceAdapter


class MetadataCollector:
    """元数据采集器"""

    def __init__(self, adapter: DataSourceAdapter, datasource_id: int):
        """
        初始化元数据采集器

        Args:
            adapter: 数据源适配器
            datasource_id: 数据源ID
        """
        self.adapter = adapter
        self.datasource_id = datasource_id

    def collect(
        self,
        databases: Optional[List[str]] = None,
        progress_callback=None
    ) -> Dict[str, Any]:
        """
        采集元数据

        Args:
            databases: 指定采集的数据库，为空则采集全部
            progress_callback: 进度回调函数

        Returns:
            采集结果统计
        """
        result = {
            "databases": 0,
            "tables": 0,
            "columns": 0,
            "errors": []
        }

        try:
            # 获取数据库列表
            all_databases = self.adapter.get_databases()

            if databases:
                target_databases = [db for db in all_databases if db in databases]
            else:
                target_databases = all_databases

            result["total_databases"] = len(all_databases)

            # 遍历数据库
            for db_idx, database in enumerate(target_databases):
                try:
                    # 获取表列表
                    tables = self.adapter.get_tables(database)
                    result["databases"] += 1
                    result["tables"] += len(tables)

                    # 遍历表
                    for table in tables:
                        try:
                            columns = self.adapter.get_columns(database, table.name)
                            result["columns"] += len(columns)
                        except Exception as e:
                            result["errors"].append({
                                "database": database,
                                "table": table.name,
                                "error": str(e)
                            })

                    # 更新进度
                    if progress_callback:
                        progress = (db_idx + 1) / len(target_databases) * 100
                        progress_callback(progress, f"已扫描数据库: {database}")

                except Exception as e:
                    result["errors"].append({
                        "database": database,
                        "error": str(e)
                    })

        except Exception as e:
            result["errors"].append({
                "error": f"采集失败: {str(e)}"
            })

        return result

    def collect_table_metadata(
        self,
        database: str,
        table: str
    ) -> Dict[str, Any]:
        """
        采集单表的元数据

        Args:
            database: 数据库名称
            table: 表名

        Returns:
            表元数据
        """
        try:
            columns = self.adapter.get_columns(database, table)
            row_count = self.adapter.get_table_row_count(database, table)

            return {
                "database": database,
                "table": table,
                "row_count": row_count,
                "columns": [
                    {
                        "name": col.name,
                        "data_type": col.data_type,
                        "is_nullable": col.is_nullable,
                        "max_length": col.max_length,
                        "default_value": col.default_value,
                        "description": col.description
                    }
                    for col in columns
                ]
            }
        except Exception as e:
            return {
                "database": database,
                "table": table,
                "error": str(e)
            }
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_metadata/test_collector.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/core/engine/metadata/collector.py tests/test_metadata/test_collector.py
git commit -m "feat: 添加元数据采集器"
```

### Task 16: 数据分布分析器

**Files:**
- Create: `backend/core/engine/metadata/analyzer.py`
- Create: `tests/test_metadata/test_analyzer.py`

- [ ] **Step 1: 编写数据分布分析器测试**

创建 `tests/test_metadata/test_analyzer.py`:

```python
import pytest
import pandas as pd
from backend.core.engine.metadata.analyzer import DataDistributionAnalyzer


def test_analyzer_analyze_numeric_column():
    """测试分析数值列"""
    df = pd.DataFrame({
        "age": [25, 30, 35, 40, 45, None, 50, 55, 60, 65]
    })

    analyzer = DataDistributionAnalyzer()
    result = analyzer.analyze_column(df, "age")

    assert result["null_count"] == 1
    assert result["null_ratio"] == 0.1
    assert result["unique_count"] == 9
    assert result["min"] == 25
    assert result["max"] == 65


def test_analyzer_analyze_string_column():
    """测试分析字符串列"""
    df = pd.DataFrame({
        "city": ["北京", "上海", "北京", "深圳", None, "上海", "北京"]
    })

    analyzer = DataDistributionAnalyzer()
    result = analyzer.analyze_column(df, "city")

    assert result["null_count"] == 1
    assert result["null_ratio"] == pytest.approx(1/7)
    assert result["unique_count"] == 3
    assert "北京" in result["top_values"]


def test_analyzer_sample_size():
    """测试采样大小限制"""
    import numpy as np

    # 创建大DataFrame
    df = pd.DataFrame({
        "value": np.random.randint(1, 100, 10000)
    })

    analyzer = DataDistributionAnalyzer(max_sample_size=1000)
    result = analyzer.analyze_column(df, "value")

    # 应该只分析采样数据
    assert result["analyzed_rows"] <= 1000
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_metadata/test_analyzer.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现数据分布分析器**

创建 `backend/core/engine/metadata/analyzer.py`:

```python
import pandas as pd
from typing import Dict, Any, Optional, List


class DataDistributionAnalyzer:
    """数据分布分析器"""

    def __init__(self, max_sample_size: int = 1000):
        """
        初始化分析器

        Args:
            max_sample_size: 最大采样数量
        """
        self.max_sample_size = max_sample_size

    def analyze_column(
        self,
        df: pd.DataFrame,
        column_name: str
    ) -> Dict[str, Any]:
        """
        分析单列的数据分布

        Args:
            df: 数据框
            column_name: 列名

        Returns:
            分析结果
        """
        if column_name not in df.columns:
            return {"error": f"列 {column_name} 不存在"}

        series = df[column_name]

        # 限制采样数量
        if len(series) > self.max_sample_size:
            sample = series.sample(n=self.max_sample_size, random_state=42)
        else:
            sample = series

        result = {
            "column_name": column_name,
            "total_rows": len(series),
            "analyzed_rows": len(sample),
            "null_count": sample.isna().sum(),
            "null_ratio": sample.isna().sum() / len(sample) if len(sample) > 0 else 0,
            "unique_count": sample.nunique(),
            "dtype": str(series.dtype)
        }

        # 非空数据分析
        non_null = sample.dropna()

        if len(non_null) == 0:
            return result

        # 根据数据类型分析
        if pd.api.types.is_numeric_dtype(series):
            result.update(self._analyze_numeric(non_null))
        else:
            result.update(self._analyze_categorical(non_null))

        return result

    def _analyze_numeric(self, series: pd.Series) -> Dict[str, Any]:
        """分析数值型数据"""
        return {
            "min": float(series.min()),
            "max": float(series.max()),
            "mean": float(series.mean()),
            "median": float(series.median()),
            "std": float(series.std()),
            "top_values": series.value_counts().head(10).to_dict()
        }

    def _analyze_categorical(self, series: pd.Series) -> Dict[str, Any]:
        """分析分类型数据"""
        value_counts = series.value_counts()

        return {
            "top_values": value_counts.head(10).to_dict(),
            "avg_length": series.astype(str).str.len().mean()
        }

    def analyze_table(
        self,
        df: pd.DataFrame
    ) -> Dict[str, Any]:
        """
        分析整表的数据分布

        Args:
            df: 数据框

        Returns:
            分析结果
        """
        result = {
            "row_count": len(df),
            "column_count": len(df.columns),
            "columns": {}
        }

        for column in df.columns:
            result["columns"][column] = self.analyze_column(df, column)

        return result
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_metadata/test_analyzer.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/core/engine/metadata/analyzer.py tests/test_metadata/test_analyzer.py
git commit -m "feat: 添加数据分布分析器"
```

---

## 阶段五：质量检测引擎

### Task 17: 质量规则定义

**Files:**
- Create: `backend/core/engine/quality/rules.py`
- Create: `tests/test_quality/test_rules.py`

- [ ] **Step 1: 编写质量规则测试**

创建 `tests/test_quality/test_rules.py`:

```python
import pytest
import pandas as pd
from backend.core.engine.quality.rules import (
    NullRatioRule,
    ValueRangeRule,
    RegexPatternRule,
    DuplicateRatioRule
)


def test_null_ratio_rule():
    """测试空值率规则"""
    df = pd.DataFrame({
        "name": ["张三", "李四", None, "王五", None]
    })

    rule = NullRatioRule("name", threshold=0.3)
    result = rule.check(df)

    assert result["passed"] is False
    assert result["null_ratio"] == 0.4
    assert result["null_count"] == 2


def test_value_range_rule():
    """测试数值范围规则"""
    df = pd.DataFrame({
        "age": [25, 30, 35, 150, 40]
    })

    rule = ValueRangeRule("age", min_value=18, max_value=65)
    result = rule.check(df)

    assert result["passed"] is False
    assert result["violation_count"] == 1
    assert result["violations"][0] == 150


def test_regex_pattern_rule():
    """测试正则模式规则"""
    df = pd.DataFrame({
        "phone": ["13812345678", "1381234567", "13987654321", "12345"]
    })

    rule = RegexPatternRule("phone", pattern=r"^1[3-9]\d{9}$")
    result = rule.check(df)

    assert result["passed"] is False
    assert result["violation_count"] == 2


def test_duplicate_ratio_rule():
    """测试重复率规则"""
    df = pd.DataFrame({
        "id": [1, 2, 3, 1, 2, 4]
    })

    rule = DuplicateRatioRule("id", threshold=0.2)
    result = rule.check(df)

    assert result["passed"] is False
    assert result["duplicate_count"] == 2
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_quality/test_rules.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现质量规则**

创建 `backend/core/engine/quality/rules.py`:

```python
import pandas as pd
import re
from typing import Dict, Any, Optional, List
from abc import ABC, abstractmethod


class QualityRule(ABC):
    """质量规则基类"""

    def __init__(self, column_name: str):
        """
        初始化规则

        Args:
            column_name: 列名
        """
        self.column_name = column_name

    @abstractmethod
    def check(self, df: pd.DataFrame) -> Dict[str, Any]:
        """
        执行检查

        Args:
            df: 数据框

        Returns:
            检查结果
        """
        pass


class NullRatioRule(QualityRule):
    """空值率规则"""

    def __init__(self, column_name: str, threshold: float = 0.1):
        """
        初始化空值率规则

        Args:
            column_name: 列名
            threshold: 阈值，超过此值则不合格
        """
        super().__init__(column_name)
        self.threshold = threshold

    def check(self, df: pd.DataFrame) -> Dict[str, Any]:
        """检查空值率"""
        if self.column_name not in df.columns:
            return {
                "rule_type": "null_ratio",
                "column_name": self.column_name,
                "passed": False,
                "error": f"列 {self.column_name} 不存在"
            }

        series = df[self.column_name]
        null_count = series.isna().sum()
        null_ratio = null_count / len(series) if len(series) > 0 else 0

        return {
            "rule_type": "null_ratio",
            "column_name": self.column_name,
            "passed": null_ratio <= self.threshold,
            "null_ratio": null_ratio,
            "null_count": int(null_count),
            "threshold": self.threshold
        }


class ValueRangeRule(QualityRule):
    """数值范围规则"""

    def __init__(self, column_name: str, min_value: Optional[float] = None,
                 max_value: Optional[float] = None):
        """
        初始化数值范围规则

        Args:
            column_name: 列名
            min_value: 最小值
            max_value: 最大值
        """
        super().__init__(column_name)
        self.min_value = min_value
        self.max_value = max_value

    def check(self, df: pd.DataFrame) -> Dict[str, Any]:
        """检查数值范围"""
        if self.column_name not in df.columns:
            return {
                "rule_type": "value_range",
                "column_name": self.column_name,
                "passed": False,
                "error": f"列 {self.column_name} 不存在"
            }

        series = df[self.column_name]

        # 过滤空值
        numeric_series = pd.to_numeric(series, errors='coerce')

        violations = []
        if self.min_value is not None:
            below_min = numeric_series < self.min_value
            violations.extend(numeric_series[below_min].dropna().tolist())

        if self.max_value is not None:
            above_max = numeric_series > self.max_value
            violations.extend(numeric_series[above_max].dropna().tolist())

        return {
            "rule_type": "value_range",
            "column_name": self.column_name,
            "passed": len(violations) == 0,
            "violation_count": len(violations),
            "violations": violations[:100],  # 最多返回100个
            "min_value": self.min_value,
            "max_value": self.max_value
        }


class RegexPatternRule(QualityRule):
    """正则模式规则"""

    def __init__(self, column_name: str, pattern: str):
        """
        初始化正则模式规则

        Args:
            column_name: 列名
            pattern: 正则表达式
        """
        super().__init__(column_name)
        self.pattern = re.compile(pattern)

    def check(self, df: pd.DataFrame) -> Dict[str, Any]:
        """检查正则模式"""
        if self.column_name not in df.columns:
            return {
                "rule_type": "regex_pattern",
                "column_name": self.column_name,
                "passed": False,
                "error": f"列 {self.column_name} 不存在"
            }

        series = df[self.column_name].astype(str)
        violations = []

        for idx, value in series.items():
            if pd.notna(value) and not self.pattern.match(value):
                violations.append(value)

        return {
            "rule_type": "regex_pattern",
            "column_name": self.column_name,
            "passed": len(violations) == 0,
            "violation_count": len(violations),
            "violations": violations[:100]
        }


class DuplicateRatioRule(QualityRule):
    """重复率规则"""

    def __init__(self, column_name: str, threshold: float = 0.05):
        """
        初始化重复率规则

        Args:
            column_name: 列名
            threshold: 阈值，超过此值则不合格
        """
        super().__init__(column_name)
        self.threshold = threshold

    def check(self, df: pd.DataFrame) -> Dict[str, Any]:
        """检查重复率"""
        if self.column_name not in df.columns:
            return {
                "rule_type": "duplicate_ratio",
                "column_name": self.column_name,
                "passed": False,
                "error": f"列 {self.column_name} 不存在"
            }

        series = df[self.column_name]
        duplicate_mask = series.duplicated(keep=False)
        duplicate_count = duplicate_mask.sum()
        duplicate_ratio = duplicate_count / len(series) if len(series) > 0 else 0

        return {
            "rule_type": "duplicate_ratio",
            "column_name": self.column_name,
            "passed": duplicate_ratio <= self.threshold,
            "duplicate_ratio": duplicate_ratio,
            "duplicate_count": int(duplicate_count),
            "threshold": self.threshold
        }
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_quality/test_rules.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/core/engine/quality/rules.py tests/test_quality/test_rules.py
git commit -m "feat: 添加质量检测规则"
```

### Task 18: 质量检测器

**Files:**
- Create: `backend/core/engine/quality/detector.py`

- [ ] **Step 1: 实现质量检测器**

创建 `backend/core/engine/quality/detector.py`:

```python
import pandas as pd
from typing import List, Dict, Any
from backend.core.engine.quality.rules import QualityRule, NullRatioRule, ValueRangeRule, RegexPatternRule, DuplicateRatioRule


class QualityDetector:
    """质量检测器"""

    def __init__(self):
        """初始化检测器"""
        self.rules: List[QualityRule] = []

    def add_rule(self, rule: QualityRule) -> None:
        """
        添加检测规则

        Args:
            rule: 质量规则
        """
        self.rules.append(rule)

    def detect(self, df: pd.DataFrame) -> Dict[str, Any]:
        """
        执行质量检测

        Args:
            df: 数据框

        Returns:
            检测结果
        """
        results = []

        for rule in self.rules:
            result = rule.check(df)
            results.append(result)

        # 计算总体通过率
        passed_count = sum(1 for r in results if r.get("passed", False))
        total_count = len(results)
        pass_rate = passed_count / total_count if total_count > 0 else 0

        return {
            "total_rules": total_count,
            "passed_rules": passed_count,
            "failed_rules": total_count - passed_count,
            "pass_rate": pass_rate,
            "results": results
        }

    @staticmethod
    def create_rule_from_config(config: Dict[str, Any]) -> QualityRule:
        """
        从配置创建规则

        Args:
            config: 规则配置

        Returns:
            质量规则实例
        """
        rule_type = config.get("rule_type")
        column_name = config.get("column_name")

        if rule_type == "null_ratio":
            return NullRatioRule(
                column_name=column_name,
                threshold=config.get("threshold", 0.1)
            )
        elif rule_type == "value_range":
            return ValueRangeRule(
                column_name=column_name,
                min_value=config.get("min_value"),
                max_value=config.get("max_value")
            )
        elif rule_type == "regex_pattern":
            return RegexPatternRule(
                column_name=column_name,
                pattern=config.get("pattern", "")
            )
        elif rule_type == "duplicate_ratio":
            return DuplicateRatioRule(
                column_name=column_name,
                threshold=config.get("threshold", 0.05)
            )
        else:
            raise ValueError(f"不支持的规则类型: {rule_type}")
```

- [ ] **Step 2: 提交**

```bash
git add backend/core/engine/quality/detector.py
git commit -m "feat: 添加质量检测器"
```

---

## 阶段六：敏感识别引擎

### Task 19: 敏感数据正则规则

**Files:**
- Create: `backend/core/engine/sensitive/patterns.py`
- Create: `tests/test_sensitive/test_patterns.py`

- [ ] **Step 1: 编写敏感数据规则测试**

创建 `tests/test_sensitive/test_patterns.py`:

```python
import pytest
from backend.core.engine.sensitive.patterns import (
    SensitivePatternMatcher,
    SensitiveType,
    SensitiveLevel
)


def test_match_chinese_id_card():
    """测试匹配中国身份证"""
    matcher = SensitivePatternMatcher()

    # 18位身份证
    assert matcher.match("id_card", "110101199001011234") == "id_card"
    assert matcher.match("id_card", "11010119900101123X") == "id_card"

    # 15位身份证
    assert matcher.match("id_card", "110101900101123") == "id_card"


def test_match_phone():
    """测试匹配手机号"""
    matcher = SensitivePatternMatcher()

    # 中国手机号
    assert matcher.match("phone", "13812345678") == "phone"
    assert matcher.match("phone", "15912345678") == "phone"
    assert matcher.match("phone", "18812345678") == "phone"


def test_match_email():
    """测试匹配邮箱"""
    matcher = SensitivePatternMatcher()

    assert matcher.match("email", "test@example.com") == "email"
    assert matcher.match("email", "user.name@domain.co.cn") == "email"


def test_match_bank_card():
    """测试匹配银行卡号"""
    matcher = SensitivePatternMatcher()

    assert matcher.match("bank_card", "6222021234567890123") == "bank_card"


def test_determine_sensitive_level():
    """测试确定敏感级别"""
    matcher = SensitivePatternMatcher()

    # 身份证是L4机密
    assert matcher.determine_level("id_card") == SensitiveLevel.L4_CONFIDENTIAL

    # 手机号是L3敏感
    assert matcher.determine_level("phone") == SensitiveLevel.L3_SENSITIVE

    # 邮箱是L2内部
    assert matcher.determine_level("email") == SensitiveLevel.L2_INTERNAL


def test_field_name_matching():
    """测试字段名匹配"""
    matcher = SensitivePatternMatcher()

    # 通过字段名判断类型
    assert matcher.guess_type_from_field_name("id_card") == "id_card"
    assert matcher.guess_type_from_field_name("mobile_phone") == "phone"
    assert matcher.guess_type_from_field_name("user_email") == "email"
```

- [ ] **Step 2: 运行测试验证失败**

```bash
pytest tests/test_sensitive/test_patterns.py -v
```

Expected: FAIL - ModuleNotFoundError

- [ ] **Step 3: 实现敏感数据规则**

创建 `backend/core/engine/sensitive/patterns.py`:

```python
import re
from enum import Enum
from typing import Optional, Dict, List


class SensitiveType(str, Enum):
    """敏感数据类型"""
    ID_CARD = "id_card"
    PHONE = "phone"
    EMAIL = "email"
    BANK_CARD = "bank_card"
    PASSPORT = "passport"
    LICENSE = "license"
    WECHAT = "wechat"
    QQ = "qq"
    FINANCIAL = "financial"
    HEALTH = "health"
    OTHER = "other"


class SensitiveLevel(str, Enum):
    """敏感级别"""
    L1_PUBLIC = "L1"
    L2_INTERNAL = "L2"
    L3_SENSITIVE = "L3"
    L4_CONFIDENTIAL = "L4"


class SensitivePatternMatcher:
    """敏感数据模式匹配器"""

    # 正则规则定义
    PATTERNS = {
        SensitiveType.ID_CARD: [
            r'^[1-9]\d{5}(18|19|20)\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])\d{3}[\dXx]$',  # 18位
            r'^[1-9]\d{5}\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])\d{3}$'  # 15位
        ],
        SensitiveType.PHONE: [
            r'^1[3-9]\d{9}$'
        ],
        SensitiveType.EMAIL: [
            r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
        ],
        SensitiveType.BANK_CARD: [
            r'^\d{16,19}$'
        ],
        SensitiveType.PASSPORT: [
            r'^[EeGg]\d{8}$',  # 护照
            r'^\d{9}$'  # 其他证件
        ],
        SensitiveType.WECHAT: [
            r'^[a-zA-Z][-_a-zA-Z0-9]{5,19}$'  # 微信号
        ],
        SensitiveType.QQ: [
            r'^[1-9]\d{4,10}$'  # QQ号
        ]
    }

    # 字段名关键词映射
    FIELD_KEYWORDS = {
        SensitiveType.ID_CARD: [
            'id_card', 'idcard', 'identity', 'identity_card',
            '身份证', '证件号', 'id_number'
        ],
        SensitiveType.PHONE: [
            'phone', 'mobile', 'telephone', 'tel',
            '手机', '电话', '联系电话', 'mobile_phone'
        ],
        SensitiveType.EMAIL: [
            'email', 'mail', 'e_mail', '邮箱', '邮件'
        ],
        SensitiveType.BANK_CARD: [
            'bank_card', 'card_no', 'card_number', 'account_no',
            '银行卡', '卡号', 'bank_account'
        ],
        SensitiveType.PASSPORT: [
            'passport', 'passport_no', '护照'
        ],
        SensitiveType.LICENSE: [
            'license', 'driving_license', '驾照', '驾驶证'
        ]
    }

    # 敏感级别映射
    LEVEL_MAPPING = {
        SensitiveType.ID_CARD: SensitiveLevel.L4_CONFIDENTIAL,
        SensitiveType.PHONE: SensitiveLevel.L3_SENSITIVE,
        SensitiveType.BANK_CARD: SensitiveLevel.L4_CONFIDENTIAL,
        SensitiveType.EMAIL: SensitiveLevel.L2_INTERNAL,
        SensitiveType.PASSPORT: SensitiveLevel.L4_CONFIDENTIAL,
        SensitiveType.LICENSE: SensitiveLevel.L4_CONFIDENTIAL,
        SensitiveType.WECHAT: SensitiveLevel.L3_SENSITIVE,
        SensitiveType.QQ: SensitiveLevel.L3_SENSITIVE,
        SensitiveType.FINANCIAL: SensitiveLevel.L4_CONFIDENTIAL,
        SensitiveType.HEALTH: SensitiveLevel.L4_CONFIDENTIAL
    }

    def match(self, sensitive_type: str, value: str) -> Optional[str]:
        """
        匹配敏感数据

        Args:
            sensitive_type: 敏感类型
            value: 待匹配值

        Returns:
            匹配的类型，不匹配返回None
        """
        try:
            stype = SensitiveType(sensitive_type)
        except ValueError:
            return None

        if stype not in self.PATTERNS:
            return None

        for pattern in self.PATTERNS[stype]:
            if re.match(pattern, str(value)):
                return stype.value

        return None

    def guess_type_from_field_name(self, field_name: str) -> Optional[str]:
        """
        根据字段名猜测敏感类型

        Args:
            field_name: 字段名

        Returns:
            敏感类型
        """
        field_lower = field_name.lower()

        for stype, keywords in self.FIELD_KEYWORDS.items():
            for keyword in keywords:
                if keyword.lower() in field_lower:
                    return stype.value

        return None

    def determine_level(self, sensitive_type: str) -> str:
        """
        确定敏感级别

        Args:
            sensitive_type: 敏感类型

        Returns:
            敏感级别
        """
        try:
            stype = SensitiveType(sensitive_type)
            return self.LEVEL_MAPPING.get(stype, SensitiveLevel.L2_INTERNAL).value
        except ValueError:
            return SensitiveLevel.L2_INTERNAL.value

    def match_all(self, value: str) -> List[Dict[str, str]]:
        """
        匹配所有可能的敏感类型

        Args:
            value: 待匹配值

        Returns:
            匹配结果列表
        """
        results = []

        for stype in self.PATTERNS.keys():
            if self.match(stype.value, value):
                results.append({
                    "type": stype.value,
                    "level": self.determine_level(stype.value)
                })

        return results
```

- [ ] **Step 4: 运行测试验证通过**

```bash
pytest tests/test_sensitive/test_patterns.py -v
```

Expected: PASS

- [ ] **Step 5: 提交**

```bash
git add backend/core/engine/sensitive/patterns.py tests/test_sensitive/test_patterns.py
git commit -m "feat: 添加敏感数据正则规则"
```

---

## 继续实施...

由于篇幅限制，以上是实施计划的前六个阶段（共约30%的完整计划）。完整计划将继续包括：

- 阶段七：FastAPI应用和API端点
- 阶段八：Celery任务系统
- 阶段九：数据源服务和元数据服务
- 阶段十：质量检测服务
- 阶段十一：敏感识别服务
- 阶段十二：Vue3前端项目初始化
- 阶段十三：前端组件开发
- 阶段十四：前端API集成
- 阶段十五：Docker部署配置
- 阶段十六：集成测试和文档

每个任务都遵循相同的TDD模式：先写测试、运行测试、实现功能、验证通过、提交代码。

该实施计划包含约150个详细任务，预计MVP开发时间为3-4个月，按优先级分为三个迭代：
- 迭代1（4周）：项目初始化 + 数据源适配器 + 元数据采集
- 迭代2（4周）：质量检测引擎 + 敏感识别引擎
- 迭代3（4周）：API服务 + 前端界面 + 部署配置
