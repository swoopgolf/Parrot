# Start here: set up the live call coach on your Mac

Parrot listens to your call, writes down what is said, and shows you what to ask
next in a small panel. This copy adds a checklist that ticks off what the other
side has already answered. The main [README](README.md) covers everything else.

Setup takes a few steps, once. After that, skip to [Every call](#every-call).

## What you need

- A Mac with Apple Silicon (M1 or newer) on macOS 14 or newer. macOS 15 is better, because it asks for audio access only.
- Xcode, free from the App Store. Open it once and accept its terms.
- Headphones.
- The call profile, a file ending in `.parrotprofile`. It is shared with you privately. **Never add it to this repo, which is public.**
- Your own Claude API key. Never put it in a file, a message or this repo.

## Set up once

**1. Build the app.** Open Terminal and paste:

```bash
git clone -b feat/call-checklist https://github.com/swoopgolf/Parrot.git
cd Parrot
make install
open /Applications/Parrot.app
```

The first build downloads its parts and takes several minutes. If you already
have the public Parrot in Applications, this replaces it. Your calls are kept.

Do not download Parrot from its website. That version has no checklist.

**2. Allow access.** Say yes to the microphone (your side) and system audio (their
side). On macOS 14 the second one is called Screen Recording, and you must quit and
reopen Parrot after allowing it.

**3. Add the profile.** Settings, Profiles, Import. Choose the `.parrotprofile`
file, look it over and accept it.

**4. Connect Claude.** Settings, Assistant:

| Setting | Choose |
|---|---|
| Live Call Assistant | On |
| Live cards | Other AI service |
| Server URL | `https://api.anthropic.com/v1/` |
| Model | `claude-sonnet-5-6` |
| API key | paste your key |
| Pace | Balanced |
| Conversation sent per request | Long, last 10 minutes |

Do not pick the option called Claude. It uses an older, weaker model.

**5. Do a practice call** with a colleague before you use it with a customer.

## Every call

1. Put headphones on. On speakers, their words can show up as yours.
2. On the Dashboard, find Brief the Assistant. Pick the call profile there, and type or paste a short brief: who they are, what was said before, what you need from this call.
3. Join the call first. Then start recording in Parrot.
4. Tell everyone the call is being transcribed, and get their consent where the law asks for it.
5. Glance at the panel, do not read from it. The top line stays put until the talk changes, so a line that has not moved is still the next thing to ask. Ignore any prompt that does not fit. Replies take about ten seconds.
6. If you share your screen, share one window, not the whole screen.

Muting yourself in Zoom does not mute Parrot. Use **Mute me** in Parrot.

A tick on the checklist can be wrong. Hover over it to see the answer it heard, and click it to take it off.

## If something goes wrong

| You see | Try |
|---|---|
| The build stops with an error | Open Xcode once and accept its terms, then run `sudo xcode-select -s /Applications/Xcode.app` and `make install` again |
| Nothing from the other side | System Settings, Privacy and Security, check Parrot is allowed, then quit and reopen it |
| Your own side goes quiet | Stop, make sure you have joined the call, then start Parrot again |
| No prompts at all | Check the Server URL, model and key above, and that the key has credit |
| No checklist in the panel | The wrong profile is selected, or this is the public app. Run `make install` again |
| macOS asks for access after every build | Run `make signing-help` |

## Getting a newer version

This copy never updates itself, on purpose. To update:

```bash
cd Parrot
git pull
make install
```

## What leaves your Mac

With Claude connected, the words of the call go to Anthropic and each reply is
billed to your key. Audio stays on your Mac unless you turn on a cloud
transcription service.
