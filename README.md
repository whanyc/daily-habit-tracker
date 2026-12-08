# Daily Habit & Weight Tracker

A small but real single-page web app: log your daily weight, tick off today's
habits, and watch the trend. Built for **MLH Global Hack Week: Open Source
Week — CHALLENGE 1: Build a Mini App with Grok Build**.

## What it does

- **Today's habits** — tick off Baduanjin, strength training, protein
  (80–100 g) and creatine (3–5 g). Habits are saved per day, and a
  Baduanjin streak counter shows consecutive days.
- **Log weight** — add a weigh-in (date + kg). Logging the same date twice
  updates that day's entry; entries can be deleted individually.
- **Overview** — latest weight, 7-day change, total entries, and a canvas
  trend line of the last 30 weigh-ins.
- **History** — full table of weigh-ins, newest first, plus a clear-all
  button.

All data is stored in the browser's `localStorage` — no server, no account,
no data leaves your device.

## Run it

Just open `index.html` in any browser. No build step, no dependencies.

## Tech

Vanilla HTML + CSS + JavaScript in a single file. No frameworks, no
external requests.

## About this project

Built as a mini app for MLH Global Hack Week: Open Source Week (Dec 4–10,
2026), Challenge 1: "Build a Mini App with Grok Build". The idea is small
on purpose — a tool I actually use every morning — and it was built and
debugged iteratively until it ran cleanly.
