# Research: sources/linux/sound/drivers/pcsp/pcsp_input.c

## Purpose
This file provides the input-subsystem bell/tone interface for the PC speaker. It registers an input device supporting `EV_SND` events and programs PIT channel 2 plus port `0x61` to generate or stop simple tones when PCM playback is not active.

## Important APIs/data structures
- `pcspkr_do_sound()` programs the PIT and speaker gate for a given counter value.
- `pcspkr_stop_sound()` stops the speaker by disabling counter 2 output.
- `pcspkr_input_event()` handles `SND_BELL` and `SND_TONE`.
- `pcspkr_input_init()` allocates, configures, and registers the input device.

## Control flow
Input initialization creates a devm-managed input device named `PC Speaker`, sets ISA identity metadata, advertises `EV_SND` with bell/tone bits, and registers it. On an input event, the handler refuses to act if PCM hrtimer playback is active or the mixer has disabled PC speaker beeps. Bell events translate nonzero value to 1000 Hz; tone events use the provided frequency. Valid frequencies become PIT counter values and are passed to `pcspkr_do_sound()`, which serializes access with `i8253_lock` and writes PIT command/data and port `0x61`.

## Dependencies
The file depends on Linux input APIs, raw I/O port access, `i8253_lock`, PIT tick rate constants from `pcsp.h`, and the global `pcsp_chip`.

## Integration points
`pcsp.c` calls `pcspkr_input_init()` during platform probe and `pcspkr_stop_sound()` during stop/suspend/shutdown. The event path coexists with ALSA PCM by checking `timer_active`.

## Risks
The code directly manipulates legacy PIT and port `0x61`, so it is platform-specific. Beep events are ignored while PCM playback is active, which is intentional but can surprise input users. Frequency values outside 21..32766 Hz stop sound rather than producing tones.

## Test/build signals
Runtime signals include an input device named `PC Speaker`, accepted `SND_BELL`/`SND_TONE` events, PIT counter programming under `i8253_lock`, no beeps while PCM is active or `pcspkr` is disabled, and stop sound clearing port `0x61` bits.
