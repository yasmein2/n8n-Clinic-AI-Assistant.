# 🏥 n8n AI Clinic Receptionist & Appointment Automation

An end-to-end automated clinic receptionist and appointment management assistant built with **n8n**, **Google Gemini**, **Telegram**, and **Google Sheets**. Designed to handle patient inquiries using clinic knowledge bases, automate appointment booking and cancellation, and dispatch scheduled daily reminders.

## 🚀 Key Capabilities

- **Context-Aware Patient Recognition:** Automatically identifies returning patients via their Telegram `Chat_ID` and greets them by name with active booking details.
- **Knowledge-Grounded Q&A:** Retrieves accurate doctor schedules, specialties, clinic hours, and consultation fees directly from the `Clinic_Info` sheet without hallucination.
- **Automated Booking & Cancellation Workflows:** Generates unique timestamp-based booking IDs (`BK-HHmmss`), converts relative dates into standardized `YYYY-MM-DD` formats, and updates appointment statuses (`Confirmed` / `Cancelled`) in real time.
- **Scheduled Daily Reminders:** Runs a daily automated workflow (`Schedule Trigger`) to notify confirmed patients (`Status = Confirmed`, `Reminder_Sent = No`) and marks `Reminder_Sent` as `Yes` to prevent duplicate alerts.
- **Human Handoff Ready:** Detects urgent medical inquiries or explicit staff requests (`[HANDOFF]`) to escalate conversations seamlessly.

## 🛠 Tech Stack

- **Workflow Orchestration:** n8n
- **LLM & Memory:** Google Gemini (`gemini-3.5-flash-lite`) + Window Buffer Memory
- **Database & Knowledge Base:** Google Sheets (`Bookings` & `Clinic_Info`)
- **Messaging Channel:** Telegram Bot API (adaptable to WhatsApp & Web Chat)

## ⚙️ Quick Setup & Node Mapping Guide

| Node / Tool Name | Service / Credential | Configuration Details |
| :--- | :--- | :--- |
| **Telegram Trigger & Send** | Telegram Bot API | Connect your Bot Token from `@BotFather`. |
| **Google Gemini Chat Model** | Google AI Studio | Add your API Key and select `models/gemini-3.5-flash-lite`. |
| **Read_Clinic_Info** | Google Sheets OAuth2 | Operation: `Get Row(s)` on sheet `Clinic_Info`. |
| **Check_Patient_Bookings** | Google Sheets OAuth2 | Operation: `Get Row(s)` on sheet `Bookings`. |
| **Book_Appointment** | Google Sheets OAuth2 | Operation: `Append Row` on sheet `Bookings` (`Status = Confirmed`). |
| **Cancel_Appointment** | Google Sheets OAuth2 | Operation: `Update Row` matching on `Booking_ID` (`Status = Cancelled`). |
| **Daily Reminder Schedule** | Schedule Trigger + Sheets | Runs daily at 10:00 AM, sends Telegram alerts, and updates `Reminder_Sent` to `Yes`. |

![Workflow Architecture](workflow_architecture.png)


> [!NOTE]
> **How to Import:** Download `Clinic_AI_Assistant.json` from this repository, open your **n8n** workspace, create a new workflow, and import the JSON file via the top-right menu.

