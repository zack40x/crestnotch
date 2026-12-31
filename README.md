# Crest

**The notch app for MacBook.** Crest is one Mac app for your whole workday, and it lives in the notch. It answers your coding agents, fills passwords and two-factor codes, records your screen, writes your meeting notes and keeps your files and clipboard close. It's a native app written in Swift, made by one independent developer.

[Download Crest](https://crestnotch.app/?ref=github) · [What's new](https://crestnotch.app/changelog?ref=github) · [Pricing](https://crestnotch.app/pricing?ref=github) · [Privacy](https://crestnotch.app/legal?ref=github)

![The Crest home page open under the MacBook notch, with music, the next meeting, the screen recorder, Drop and the weather](images/home.webp)

## What it does

- **Answers your coding agents.** When Claude Code, Codex or Copilot CLI asks for permission, the prompt waits in the notch and you press Allow or Deny there. You see the whole command, or the file and the lines it changes, before you allow it. Claude Code's questions come up as cards you answer in the notch.
- **Finds and does things.** Press the notch and type to find apps, files, logins and songs, or to do something like "timer 10" or "dark mode".
- **Fills passwords and 2FA codes.** They fill in Safari, and in Chrome with the Crest Passwords extension. Syncing them to your other Macs is free and end-to-end encrypted.
- **Records your screen.** The video comes out already edited: it zooms in where you clicked and speeds up the quiet parts. You can cut it, blur things and add captions. No watermark.
- **Writes your meeting notes.** The transcript, the summary and the to-dos are written on your Mac, with no bot in the call. This part needs macOS 26 and an Apple chip.
- **Holds your files.** Drop files on the notch, then drag them out wherever you need them. Drop sends them as encrypted links that open in any browser.
- **Keeps your clipboard history,** and shows the song that's playing.

![Claude Code asking to run the tests, with Allow and Deny in the MacBook notch](images/agents.webp)

![The Crest video editor after a screen recording](images/record.webp)

![Meeting notes in the notch: a summary, the decisions and the to-dos](images/meetings.webp)

![A saved login in the notch](images/passwords.webp)

## Get it

- Download from [crestnotch.app](https://crestnotch.app/?ref=github). The DMG is signed and notarized by Apple.
- Or with Homebrew: `brew install --cask crest`

Crest runs on macOS 14 or later, on Apple silicon and Intel Macs. On a Mac without a notch it shows a small pill at the top of the screen.

## Pricing

Everything is free to try for 7 days, with no account and no card. After that Crest is **$24.99 once** for 2 Macs, with all future updates included. The screen recorder, the meeting notes, passwords and 2FA codes are all in it. Drop + Cloud is an optional plan for encrypted storage and bigger sends. Full details are on [the pricing page](https://crestnotch.app/pricing?ref=github).

If you use Claude Code, there is also a small open source plugin: [crest-claude-code](https://github.com/zack40x/crest-claude-code).

## Privacy

The [privacy page](https://crestnotch.app/legal?ref=github) lists exactly what Crest collects and what stays on your Mac.

## About this repository

This is Crest's public home on GitHub: release notes, and a place to report bugs or ask for features in [Issues](../../issues). Crest's source code is not published here. Each release links to its DMG on crestnotch.app.

Questions, or something broken? Open an issue, or write to contact@crestnotch.app.

Made by [Zakaria Swaidan](https://crestnotch.app/facts?ref=github).
