# Install Echo

Echo turns your speech into text in any app on your Mac. Hold a key, talk, let go, and the words
land where your cursor is. It uses Plivo for speech and, if you want it, Claude to tidy the text.

**Apple silicon Macs only (M1 or later), macOS 13 or later.** The current version is 0.2.3.

## Before you start

- **A Plivo account's Auth ID and Auth Token.** They're on the first page of Plivo's console.
  Echo keeps them in your Mac's keychain, and Plivo bills that account for the speech you send.
- **Claude Code, signed in** (optional, for Cleanup and Rewrite). Run `claude` once in Terminal
  and sign in. Each dictation Echo tidies is one Claude call from your plan's limit. Without it,
  Echo types your words as you said them.

## Install

1. Download **[Echo.dmg](https://github.com/vedang-patil-23/echo-releases/releases/latest/download/Echo.dmg)**.
2. Open it and drag **Echo** onto **Applications**.
3. Open Echo from Applications. macOS says "Apple could not verify Echo is free of malware".
   Press **Done**. Echo isn't signed by Apple yet, so this happens once.
4. Open **System Settings › Privacy & Security**. Scroll down to "Echo was blocked to protect
   your Mac" and press **Open Anyway**.
5. macOS asks once more: press **Open Anyway**, then use your Mac password or Touch ID. Echo
   opens.

On macOS 14 and earlier, step 4 also works as right-click Echo › **Open** › **Open**.

## The first minutes

- Echo opens on setup: Plivo, then Talk, then Type anywhere. It asks for the microphone and
  Accessibility on the way.
- **If macOS asks "Echo wants to use your confidential information stored in plivo-dictation in
  your keychain", choose Always Allow.** It can ask again after an update, until Echo is signed by
  Apple.
- Then hold **Right Command** anywhere and talk.

## Updates

Echo checks once a week and installs an update by itself when the Mac has been idle for a while,
never during a dictation or a call. Settings › Advanced › Updates has Check now and a switch to
turn this off.

## Remove Echo

Settings › Advanced › **Remove Echo from this Mac** disconnects the AI apps, deletes Echo's keys
and data after you confirm, and moves Echo to the Trash. Dragging Echo to the Trash on its own
leaves those behind.

---

This repository holds Echo's builds and the file its updater reads. `Echo.app.tar.gz` in each
release is the updater's pack, not an installer: download Echo.dmg instead.
