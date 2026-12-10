<p align="center">
  <img src="https://raw.githubusercontent.com/vocalis-labs/.github/main/profile/banner.png" alt="Vocalis: speak in any language, clean text appears at your cursor" width="100%">
</p>

<p align="center">
  <a href="https://github.com/vocalis-labs/.github/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-1f1c18?style=flat-square"></a>
  <img alt="Platform: Windows 10 and 11" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1f1c18?style=flat-square">
  <img alt="Built with Rust and Tauri 2" src="https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri%202-1f1c18?style=flat-square">
  <img alt="Telemetry: none" src="https://img.shields.io/badge/telemetry-none-2f7d4f?style=flat-square">
</p>

**Vocalis Labs** builds open-source voice tools for people who write in more than one language.
Our first project is **Vocalis**, a voice typing app for Windows: hold a key and talk, or talk
hands-free, and clean text appears wherever your cursor is: email, chat, documents, code editors.

## Projects

| Project | What it is | Status |
|---|---|---|
| **[Vocalis](https://github.com/vocalis-labs/vocalis)** | Real-time voice typing for Windows in 100+ languages, with AI cleanup, mixed-language support and a personal dictionary. Rust + Tauri 2. | Stable [1.1.0](https://github.com/vocalis-labs/vocalis/releases/tag/v1.1.0) · Beta [1.1.1 Beta 1](https://github.com/vocalis-labs/vocalis/releases/tag/v1.1.1-beta.1) |

## What makes Vocalis different

- **Types while you talk.** In hands-free mode each word lands at the cursor as you say it, and every sentence is tidied in place when you pause.
- **Mixed languages, written correctly.** Say "আজকে meeting টা cancel হয়ে গেছে" and get exactly that: Bangla in Bangla letters, English in English letters. The same works for Hindi, Urdu, Arabic, Spanish and many more.
- **Works in any app.** Browsers, Office, chat apps, terminals and code editors.
- **Learns your words.** Fix a word once and Vocalis gets it right from then on. Names and terms go in a personal dictionary.

## Your data

We think voice software has to earn trust, so the rules are simple and checkable in the source code:

| Promise | What it means |
|---|---|
| **No Vocalis server** | Audio and text go directly from your PC to Google's Gemini API, using your own API key. |
| **No account, no telemetry** | Vocalis sends nothing about you or your usage anywhere. |
| **Encrypted on your PC** | Keys, settings, history and recordings are encrypted with Windows DPAPI for your Windows account. |
| **You decide what is kept** | History can be deleted automatically after a period you choose, or switched off. |
| **Open source** | MIT licensed. Anyone can read, build and audit every line. |

## How we work

- **Every change is reviewed.** Nothing merges automatically; each pull request needs a maintainer's approval and passing checks.
- **Every change is tested.** About 190 Rust tests, including thousands of recorded cases that pin how prompts, languages and learned corrections behave.
- **Dependencies are watched.** Automated updates and security audits run weekly; updates that break the build are not merged.
- **International standards.** [Conventional Commits](https://www.conventionalcommits.org), [Semantic Versioning](https://semver.org) with stable and beta channels, [Keep a Changelog](https://keepachangelog.com), the [Contributor Covenant](https://www.contributor-covenant.org) and coordinated vulnerability disclosure.
- **Releases are traceable.** Versions follow [Semantic Versioning](https://semver.org), every release has a changelog, and installers are published with SHA-256 checksums.

## Get involved

Bug reports, language fixes and ideas are welcome: [open an issue](https://github.com/vocalis-labs/vocalis/issues/new/choose)
or start a [discussion](https://github.com/vocalis-labs/vocalis/discussions).
Please read our [Code of Conduct](https://github.com/vocalis-labs/.github/blob/main/CODE_OF_CONDUCT.md)
and [contribution guide](https://github.com/vocalis-labs/.github/blob/main/CONTRIBUTING.md).

**Security:** please report vulnerabilities privately as described in our
[security policy](https://github.com/vocalis-labs/.github/blob/main/SECURITY.md), never in a public issue.

<sub>Vocalis is an independent project and is not affiliated with Google. "Gemini" is a trademark of Google LLC.</sub>
