# Research: sources/linux/sound/core/info_oss.c

## Purpose
This file implements the OSS-compatible `/proc/asound/oss/sndstat` reporting path. It stores per-card OSS device description strings and formats a legacy sndstat view.

## Important APIs/Data Structures
The main API is `snd_oss_info_register(dev, num, string)`, which stores or removes strings in `snd_sndstat_strings[SNDRV_CARDS][SNDRV_OSS_INFO_DEV_COUNT]`. `snd_sndstat_proc_read()` emits the full text report.

## Control Flow
Registration validates device and card indices, duplicates the supplied string, or frees the old string when passed `NULL`. The proc read prints fixed OSS emulation headers, kernel version data, card long names via `snd_card_info_read_oss()`, and each OSS device category through `snd_sndstat_show_strings()`. `snd_info_minor_register()` initializes the string table and registers `sndstat` below `snd_oss_root`.

## Dependencies
It depends on ALSA info/proc helpers, OSS minor definitions, UTS kernel metadata, and `snd_card_info_read_oss()` from `init.c`. A mutex protects the string table.

## Integration Points
OSS PCM, MIDI, timer, synth, and mixer emulation code can register category strings here. `mixer_oss.c` registers mixer names when an OSS mixer device is created.

## Risks
The name `snd_oss_info_register()` handles both register and unregister via `NULL`; callers must not retain freed strings. The table is fixed by card number and device category, so card-number reuse after hotplug depends on callers unregistering correctly.

## Test/Build Signals
Build requires OSS emulation/proc support. Runtime validation is reading `/proc/asound/oss/sndstat` with and without registered OSS devices, and checking that device strings disappear after card/module removal.
