# Fluorite

**A study notebook that turns lecture PDFs into notes, flashcards and quizzes.**

![Illustration: a lecture page becomes a summary, a flashcard and a quiz](assets/cover.jpg)

Lecture slides, notes and flashcards usually live in three different apps. Fluorite keeps them together: open a lecture PDF, write on it, ask about a page you don't understand, and turn it into cards.

> This repository is the project page. The source code is private.

## What it does

- **Write on the PDF.** Handwriting, text and voice notes on top of the lecture slides.
- **Ask about a page.** Explain, summarise, create cards, quiz, or exam mode.
- **Review.** Flashcards sorted into folders and decks.
- **Work offline.** Installable as a web app; changes made offline are kept on the device and sent later.

![Fluorite start screen with the PDF upload](assets/home.jpg)

<sub>The start screen. The cover above is an illustration; the interface is currently in Turkish.</sub>

![Flashcard decks](assets/cards.jpg)

## From workflow to app

The first version was an n8n workflow called *AI Lecture Summarizer*. It connected Telegram, the Gemini API and Google Drive to summarise lecture material. It worked, but a summary in a chat is hard to study from. Fluorite puts the same idea where the studying happens.

## How it is built

| Part | Technology |
| --- | --- |
| Client | JavaScript without a framework, Progressive Web App |
| Accounts, sync, files | Supabase |
| AI | Gemini API, called from a Supabase Edge Function |

- **The API key never reaches the browser.** AI requests go through the server function, for signed-in users only.
- **Offline changes are not lost.** A review of version 1.12 showed that notes written offline could be deleted during sync. Version 1.13 fixes this, and ten automated tests cover the cases: lost connection, closing the app while offline, deleting on another device, switching accounts, full storage.

## Status

In development, version 1.13. Not publicly released yet. Sync is covered by automated tests, but has not been used by real users so far. The interface is currently in Turkish.
