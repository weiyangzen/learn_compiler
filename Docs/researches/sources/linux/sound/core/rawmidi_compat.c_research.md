# Research: sources/linux/sound/core/rawmidi_compat.c

Purpose

This file provides 32-bit compatibility translations for RawMIDI ioctls when a 32-bit userspace talks to a 64-bit kernel. It is included from `rawmidi.c` under `CONFIG_COMPAT` rather than built as a standalone object.

Important APIs/Data Structures

- `struct snd_rawmidi_params32` mirrors RawMIDI parameter fields using compat-sized layout.
- `struct compat_snd_rawmidi_status64` mirrors the 64-bit status ioctl layout with `compat_timespec64`.
- The compat ioctl handler translates `SNDRV_RAWMIDI_IOCTL_PARAMS32`, `SNDRV_RAWMIDI_IOCTL_STATUS32`, and related status variants into native RawMIDI operations.
- The file relies on native helpers and structures from the including `rawmidi.c` context.

Control Flow

The compat file receives an ioctl command and compat pointer, copies the 32-bit structure from userspace, converts fields into native `snd_rawmidi_params` or status storage, calls the same RawMIDI parameter/status logic used by native ioctls, and copies translated results back to userspace. Unsupported commands fall through to the native ioctl-compatible path where possible.

Dependencies

It depends on `<linux/compat.h>` for compat pointer and timespec types. Its actual RawMIDI symbols are supplied by textual inclusion into `rawmidi.c`, so changes must be checked with that file's static helper names and ioctl switch behavior.

Integration Points

The integration point is `snd_rawmidi_f_ops.compat_ioctl`, which is set to the compat handler only when `CONFIG_COMPAT` is enabled. The handler preserves ABI compatibility for 32-bit ALSA applications issuing RawMIDI parameter and status ioctls.

Risks

Layout drift between native and compat structures can corrupt userspace ABI. Timestamp conversions are sensitive because status structs include time fields. Because this file is included into `rawmidi.c`, name changes or static helper refactors in the parent file can break compat builds without changing this file directly.

Test/Build Signals

Build with `CONFIG_COMPAT=y` is the key signal. Runtime validation should issue RawMIDI params and status ioctls from a 32-bit userspace or compat test harness and compare results with native 64-bit behavior.
