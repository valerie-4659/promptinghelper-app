<p align="center">
  <img src="assets/banner.jpg" alt="Octarine" width="100%">
</p>

<h1 align="center">Octarine</h1>

<p align="center">
  A desktop studio for AI pictures, video and sound.<br>
  You keep your characters, build prompts, render, repair and go on to video and sound, in one app.
</p>

<p align="center">
  <a href="https://github.com/valerie-4659/promptinghelper-app/releases"><b>Download</b></a> ·
  <a href="docs/PromptingHelperQuickstart.pdf">Quickstart (PDF)</a> ·
  <a href="docs/PromptingHelperOverview.pdf">Overview (PDF)</a> ·
  <a href="docs/PromptingHelperGuide.pdf">User guide (PDF)</a> ·
  <a href="https://github.com/valerie-4659/promptinghelper-app/issues">Report a problem</a>
</p>

<p align="center">
  <sub>Octarine is the new name of Prompting Helper. This repository and the guide files keep the old name, so existing links still work.</sub>
</p>

---

## What it does

A picture usually takes many steps and many tries. Octarine keeps them together and hands the
result of one step to the next. You can start anywhere and use only the parts you need.

| | |
|---|---|
| **Characters** | A saved description of one person: face, hair, body, clothes. Build them once and put them into any picture. |
| **Current Job** | Choose who is in the picture, where they are and how it looks. The prompt is laid out the way your model reads it: tags for a tag model, sentences for a sentence model. |
| **Lineup** | Checkpoints, LoRAs or settings side by side, each over several seeds, so you can tell a good setup from a lucky seed. |
| **Images** | Your picture shelf, with the prompts. An AI can read a picture into a prompt, and your own characters take the places of its people. |
| **Canvas and Enlarge** | Repair a render by hand or have a part drawn again. Then try several upscalers and keep the winner. |
| **Storyboard** | Plan scenes and shots, make a start picture for every clip, render the clips and approve them. |
| **Video editor and Sound editor** | Clips on a timeline, set to a song, with transitions, effects and words. Voice, music and sounds on tracks. |
| **Audio and Texts** | Songs, voiceovers, stories, articles and poems. |
| **Models and Workflows** | Checkpoints and LoRAs with their own settings. Ready-made ComfyUI pipelines come with the app, and you can bring your own workflow. |

## Where it renders

ComfyUI paints the pictures. It is a separate program: Octarine can set it up, start it and give
it the work, or use a ComfyUI you already have.

- **This computer**, with your own graphics card.
- **Another PC** at home, or a rented cloud PC on RunPod.
- **Comfy Cloud**, with your own account and key.

AI services are optional and run on your own key: Grok, OpenAI, Gemini, Claude, GLM, OpenRouter,
OpenUncensored, or Ollama on your own computer. You can build and copy prompts without one.

A phone on your home network can open a small version of the app, a small window on top shows
your last render while you work in another program, and your own Claude Desktop or Claude Code
can render by asking.

## Guides

- **[Quickstart](docs/PromptingHelperQuickstart.pdf)** (PDF, 11 pages): from the download to a
  first picture. Install, ComfyUI set up for you, a checkpoint, a first job, a character, Draft
  and Prod, and keeping the picture.
- **[Overview](docs/PromptingHelperOverview.pdf)** (PDF, 13 pages): what the app does, on a few
  pages.
- **[User guide](docs/PromptingHelperGuide.pdf)** (PDF, 434 pages): the whole app,
  chapter by chapter, from the first install to a finished storyboard. The chapters are
  Getting Started, Dashboard, Jobs & Productions, The Current Job, Regions, References & Masks, Lineup, Tuning & AI check, Flows, Storyboard, Texts, Audio: Songs & Voiceovers, Canvas & Enlarge, Video, The Video Editor, The Sound Editor, Characters, Poses, Backgrounds, Wildcards & LUTs, Styles, Images, Mix Board, Model Library, Workflows & Generators, Machines, Settings, Services & Storage, The Phone, Floating HUD, Claude in the App, and Backup & Moving.

## Install

Octarine runs on Windows 10 or later (64-bit), macOS 12 or later (Apple silicon and Intel) and
Linux (64-bit).

Take the newest [release](https://github.com/valerie-4659/promptinghelper-app/releases) that has a file for your system. Some releases are for
Windows only. Their notes say so and link to the newest release with Mac and Linux files.

| System | File |
|---|---|
| Windows | `Octarine-<version>.exe` |
| macOS | `Octarine-<version>.dmg` |
| Linux | `.AppImage` or `.deb` |

### One warning on the first start

The app is not signed with a paid certificate, so your system asks once.

- **Windows** ("Windows protected your PC"): click **More info**, then **Run anyway**.
- **macOS**: open the app once and close the message that blocks it. Then open
  **System Settings › Privacy & Security** and press **Open Anyway**.

On Windows and with the AppImage the app can install a new version itself. On a Mac and with the
`.deb` it tells you that one is out, and you install it yourself.

## What you need to render at home

- An NVIDIA graphics card with 8 GB or more, or a Mac with Apple silicon. The setup assistant
  also offers AMD and Intel Arc cards.
- About 10 GB of disk for ComfyUI, plus 10 to 40 GB per base model.

Without such a card you can render on Comfy Cloud or a rented cloud PC, or use the app for
prompts only.

## Your data

There is no account. Characters, prompts, pictures and settings are files in folders on your
computer. A service you connect receives what you send to it. The app asks GitHub whether a new
version is out.

## Something broken?

[Open an issue](https://github.com/valerie-4659/promptinghelper-app/issues/new) and include your system, the version number from the bottom of
the sidebar, and what you did just before it went wrong.

## About this repository

This is where the releases and the issue tracker live. The source is not public.

---

<p align="center">
  <sub>Built by Valerie</sub>
</p>
