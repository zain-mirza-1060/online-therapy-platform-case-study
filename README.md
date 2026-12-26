# Modular Online Therapy Delivery Platform

> A large Django application that delivers structured online mental-health therapy programs to patients, with tools for therapists, supervisors and administrators.

**Period:** Dec 2019 – Feb 2021 · **Role:** Backend Engineer · **Team:** Product engineering team

## Overview

The platform supports digital mental-health care. Patients work through guided treatment programs made up of modules, complete clinical questionnaires, track their mood and behaviour, and communicate with their therapist. Therapists, supervisors and administrators use dedicated tooling to review progress, manage content and oversee care.

Each clinical capability is built as its own self-contained application inside a single codebase. Deployments choose which capabilities to enable, so one codebase can serve different programs and organisations. Sensitive access is protected with two-factor authentication, and the system integrates with external healthcare and video services.

## My contribution

- Built and maintained Django apps for clinical therapy features in a modular monolith
- Worked on the security model, including 2FA across admin and API, and the extended CMS permissions layer
- Implemented background jobs for integrations, with factory-based tests and CI linting

## Architecture

The system is a modular Django monolith made up of 30+ feature apps, a vendored content-management system, and a REST API layer. A WSGI application server fronts the application, a relational database stores data, cloud services provide file storage and secrets, and a scheduled-task component handles background work and outbound synchronisation with an external healthcare records system. Video sessions use a third-party video provider.

```mermaid
flowchart LR
    subgraph sg1["Client"]
        n_browser["Patient/Therapist Browser"]
    end
    subgraph sg2["Backend"]
        n_django["Clinical Feature Apps"]
        n_api["REST API"]
        n_cms["Pages CMS"]
        n_tasker["Scheduled Task Runner"]
    end
    subgraph sg3["Data"]
        n_db[("Relational Database")]
        n_cloud[("Cloud Object Storage and Secrets")]
    end
    subgraph sg4["Infrastructure"]
        n_wsgi["WSGI Application Server"]
    end
    subgraph sg5["External services"]
        n_video{{"Third-party Video Service"}}
        n_ehr{{"External Healthcare Records System"}}
    end
    n_browser -->|HTTPS requests| n_wsgi
    n_wsgi -->|WSGI| n_django
    n_django -->|serves REST endpoints| n_api
    n_django -->|renders content pages| n_cms
    n_django -->|ORM| n_db
    n_django -->|media and secrets| n_cloud
    n_django -->|video sessions| n_video
    n_tasker -->|syncs records| n_ehr
    n_tasker -->|scheduled jobs| n_db
```

**How it works**

1. Patients and therapists use the web interface over HTTPS; requests are served by the WSGI server and routed to the relevant feature app.
2. Feature apps read and write via the ORM to a relational database (PostgreSQL in production, SQLite for development).
3. A REST API, enabled by a setting, exposes profile and authentication endpoints.
4. Content pages are rendered by the embedded CMS, with a resource library for therapy material.
5. Media and secrets are held in cloud object storage and a secrets manager.
6. Video therapy sessions are brokered through an external video service.
7. Scheduled jobs run periodic tasks and export records and results to an external healthcare system.

## Key capabilities

**Treatment delivery**
- Therapy programs split into modules that unlock according to group configuration and after the first assessment.
- Condition-specific programs, including PTSD, grief and low-mood/loneliness.
- A therapy resource library.

**Assessment and self-monitoring**
- Clinical questionnaires bundled into scheduled assessments, with scoring and progress tracking.
- Mood tracker, behavioural experiments, triggers and blocking-thought tools.

**Communication**
- Patient–therapist secure messaging with alerts and out-of-office handling.
- Therapy video conferencing.

**Security and access**
- Two-factor authentication with OTP devices, a 2FA-protected admin, and token-based API authentication.

**Content and integration**
- Custom pages CMS with page-level permissions.
- Export of records and results to a healthcare records system.
- Scheduled background tasks.

## Engineering highlights

- Modular monolith: one app per clinical feature, loaded conditionally from per-deployment settings modules.
- Security-first access model with 2FA across admin and API.
- Vendored and extended CMS with its own permissions layer.
- Cron-style and task-runner based background processing for integrations.
- Reproducible builds using Nix flakes and Poetry-managed dependencies.
- CI pipeline enforcing formatting and linting (Black, Ruff).
- Tests using factories and mocked cloud services.
- Cloud-managed secrets rather than in-repo credentials.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.13 |
| Framework | Django 4.2, Django REST Framework |
| Database | PostgreSQL, SQLite (development) |
| Server | Gunicorn |
| Cloud | AWS (S3, Secrets Manager) via boto3 |
| Video | Third-party video SDK |
| Frontend / content | TinyMCE, django-mptt, django-taggit, Pillow, sorl-thumbnail |
| Auth | OTP-based 2FA, python-jose, PyJWT |
| Scheduling | django-cron, custom task runner |
| Build / tooling | Poetry, Nix flakes, Black, Ruff |
| Testing | factory-boy, moto |
| CI | Hosted container-based CI |

## About this repository

The source code for this system is proprietary and is not included; this repository contains only this case study.
