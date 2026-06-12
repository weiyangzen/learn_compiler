# Research: sources/linux/sound/last.c

## Purpose
This file provides a late boot diagnostic that prints the ALSA sound card list after normal initialization has completed. It is informational only and does not register devices or alter sound card state.

## Important APIs and Data Structures
The only function is `alsa_sound_last_init()`, registered with `late_initcall_sync()`. It uses `SNDRV_CARDS`, `snd_card_ref()`, `snd_card_unref()`, and `struct snd_card::longname`.

## Control Flow
At late init time, the function prints `ALSA device list:`, iterates card indices from zero to `SNDRV_CARDS - 1`, takes a reference to each present card, prints its index and long name, releases the reference, and counts successful entries. If none are found, it prints `No soundcards found.`

## Dependencies
The file depends on the ALSA core card registry and Linux initcall infrastructure. It includes `<linux/init.h>` and `<sound/core.h>`.

## Integration Points
The integration point is boot logging. Since it runs after ALSA card registration paths, it gives users and developers a final summary of detected sound devices.

## Risks
Risk is low. The function depends on the card registry being safe to reference at late init time and uses kernel logging only. It intentionally ignores absent card slots.

## Test and Build Signals
Build success requires ALSA core definitions. Runtime signals are boot log lines listing `#<index>: <longname>` or the no-soundcards message. A missing list when cards are registered would point to card registration timing or `snd_card_ref()` behavior, not this file alone.
