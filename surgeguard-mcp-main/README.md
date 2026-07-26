# Care360 – Hospital Management System with SurgeGuard

> A comprehensive **Hospital Management System** powered by the **Model Context Protocol (MCP)**, featuring hospital operations, patient management, and an advanced **Surge Command Simulation** for emergency preparedness.

![Model Context Protocol](https://img.shields.io/badge/Model%20Context%20Protocol-MCP-blue)
![Built with NitroStack](https://img.shields.io/badge/Built%20with-NitroStack-0A66FF)
![Next.js](https://img.shields.io/badge/Frontend-Next.js-black)
![TypeScript](https://img.shields.io/badge/Language-TypeScript-blue)
![Status](https://img.shields.io/badge/status-live-brightgreen)

---

# Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Hospital Management Modules](#hospital-management-modules)
- [SurgeGuard Command Center](#surgeguard-command-center)
- [MCP Tools](#mcp-tools)
- [Tech Stack](#tech-stack)
- [Live Demo](#live-demo)
- [Getting Started](#getting-started)
- [Connect to an MCP Client](#connect-to-an-mcp-client)
- [Project Structure](#project-structure)
- [Safety Notice](#safety-notice)
- [Useful Commands](#useful-commands)
- [Contributing](#contributing)
- [License](#license)

---

# Overview

**Care360** is a modern **Hospital Management System (HMS)** built using the **Model Context Protocol (MCP)** and **NitroStack**.

It combines everyday hospital workflows with **SurgeGuard**, an incident-command simulation platform that enables administrators to monitor hospital capacity, staffing, patient flow, emergency response planning, and operational readiness.

Designed for AI-powered healthcare workflows, Care360 allows MCP-compatible AI assistants (Claude, Cursor, ChatGPT MCP clients, etc.) to securely interact with hospital operations through structured tools, resources, and prompts.

> **Note**
>
> This project is an educational and demonstration platform using **synthetic data only**. It is **not a clinical system**, must **not receive protected health information (PHI)**, and **must not be used for directing patient care**.

---

# Key Features

## Hospital Management

- Patient Registration
- Doctor Management
- Appointment Scheduling
- Electronic Medical Records (Demo)
- Billing & Administration
- Department Management
- Staff Management
- Hospital Dashboard
- AI-assisted hospital operations using MCP

## SurgeGuard Simulation

- Real-time hospital capacity monitoring
- Patient queue pressure tracking
- Qualified staffing readiness
- Incident command dashboard
- Emergency surge simulation
- Safe response plan generation
- Policy-gated plan approval workflow
- Audit history
- Shared operational state
- Snapshot-based decision planning

## MCP Features

- MCP-native architecture
- Compatible with Claude, Cursor, and other MCP clients
- Structured Tools
- Structured Resources
- Prompt Templates
- NitroStack deployment
- Secure environment variable support
- Modular and composable MCP services

---

# Architecture

```
                    +----------------------+
                    |  MCP AI Client       |
                    | Claude / Cursor      |
                    +----------+-----------+
                               |
                               |
                        Model Context Protocol
                               |
        -------------------------------------------------
        |                                               |
+----------------------+                   +-------------------------+
| Care360 HMS          |                   | SurgeGuard Engine       |
|                      |                   |                         |
| Patients             |                   | Capacity Monitoring     |
| Doctors              |                   | Queue Pressure          |
| Appointments         |                   | Staffing Readiness      |
| Billing              |                   | Response Planning       |
| Departments          |                   | Incident Command        |
+----------------------+                   +-------------------------+
                |
        Shared Hospital Database
```

---

# Hospital Management Modules

### Patients

- Register Patients
- View Patient Records
- Update Patient Details
- Appointment History

### Doctors

- Doctor Profiles
- Department Assignment
- Availability
- Consultation Schedule

### Appointments

- Book Appointments
- Cancel Appointments
- Reschedule
- Daily Schedule

### Administration

- Billing
- Staff Records
- Department Management
- Reports

---

# SurgeGuard Command Center

The integrated **SurgeGuard** module provides an operational dashboard for hospital incident management.

### Operational Views

| View | Purpose |
|------|----------|
| Surge Command Center | Monitor hospital status |
| Incident Brief | Current emergency summary |
| Capacity Board | Bed occupancy |
| Queue Pressure | Waiting patients |
| Staffing Readiness | Available qualified staff |
| Response Plan Comparison | Compare operational plans |
| Safety Check | Validate selected plan |
| Candidate Plan Review | Review actions |
| Execution Monitor | Execute approved plans |

---

# MCP Tools

Care360 exposes the following MCP tools.

| Tool | Description |
|------|-------------|
| hospital_dashboard | Hospital overview |
| manage_patients | Patient operations |
| manage_doctors | Doctor management |
| manage_appointments | Appointment scheduling |
| surge_command_center | Operational dashboard |
| refresh_surgeguard_view | Refresh widgets |
| show_incident_brief | Incident summary |
| show_capacity | Capacity dashboard |
| show_queue_pressure | Queue monitoring |
| show_staffing_readiness | Staffing analysis |
| simulate_surge_change | Trigger synthetic surge |
| generate_safe_plans | Generate response plans |
| check_plan_safety | Validate plans |
| review_surge_plan | Review response |
| approve_safe_plan | Human approval |
| execute_approved_plan | Execute approved plan |

---

# Tech Stack

- MCP (Model Context Protocol)
- NitroStack
- TypeScript
- Node.js
- Next.js
- React
- SQLite (Demo)
- PostgreSQL (Reference Schema)
- npm

---

# Live Demo

**MCP Endpoint**

```
https://medflow-6a653888-team-tomatoes-amrita-university-coimbatore.app.nitrocloud.ai
```

Configure your MCP client using:

```json
{
  "mcpServers": {
    "care360": {
      "url": "https://medflow-6a653888-team-tomatoes-amrita-university-coimbatore.app.nitrocloud.ai"
    }
  }
}
```

---

# Getting Started

## Prerequisites

- Node.js 20+
- npm 10+
- NitroStack Studio
- MCP-compatible client

## Clone Repository

```bash
git clone https://github.com/your-username/care360.git

cd care360
```

## Install

```bash
npm ci

npm run install:widgets
```

## Environment

```bash
cp .env.example .env
```

No environment variables are required for the synthetic demo.

---

## Development

```bash
npm run dev
```

The MCP server runs using STDIO while widgets are served at

```
http://localhost:3001
```

---

# Connect to an MCP Client

Example configuration:

```json
{
  "mcpServers": {
    "care360": {
      "url": "https://medflow-6a653888-team-tomatoes-amrita-university-coimbatore.app.nitrocloud.ai"
    }
  }
}
```

Restart your MCP client to access the available tools.

---

# Project Structure

```
care360/
│
├── data/
├── reference/
│   └── database/
│
├── scripts/
│
├── src/
│   ├── contracts/
│   ├── health/
│   ├── modules/
│   │   ├── hospital/
│   │   └── surgeguard/
│   └── widgets/
│
├── .env.example
├── package.json
├── README.md
└── PRODUCTION_READINESS.md
```

---

# Safety Notice

This project:

- Uses synthetic hospital data
- Does not store patient identifiers
- Does not connect to clinical systems
- Is intended solely for demonstrations, hackathons, education, and MCP experimentation

Approval and execution of emergency response plans remain separate human-controlled actions.

---

# Useful Commands

| Command | Description |
|----------|-------------|
| npm run dev | Development environment |
| npm run build | Production build |
| npm run typecheck | TypeScript checks |
| npm run test | Run simulation tests |
| npm run check | Validate project |
| npm run ci | Full CI pipeline |
| npm run start:prod | Start production server |

---

# Future Enhancements

- Laboratory Management
- Pharmacy Module
- Inventory Management
- AI Medical Assistant
- Emergency Ambulance Tracking
- Predictive Bed Occupancy
- Real-time Hospital Analytics
- Multi-Hospital Support
- Role-Based Access Control
- Cloud Database Integration

---

# Contributing

Contributions are welcome.

Before submitting a pull request, ensure the project passes:

```bash
npm run ci
```

Please do not commit:

- Secrets
- API Keys
- PHI
- Patient Data
- Local Databases
- Logs
- Generated Files

---

# License

MIT License © 2026

---

## Built With ❤️

**Care360** is built using:

- Model Context Protocol (MCP)
- NitroStack
- Next.js
- React
- TypeScript
- Node.js

Bringing together intelligent hospital management and emergency surge command simulation in a single AI-native healthcare platform.
