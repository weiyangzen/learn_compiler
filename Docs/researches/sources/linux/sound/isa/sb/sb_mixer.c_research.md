# Research: sources/linux/sound/isa/sb/sb_mixer.c

## Purpose
This file implements Sound Blaster mixer register access, ALSA mixer control construction, hardware-specific control tables, mixer initialization, and suspend/resume register save/restore for SB-family cards and clones.

## Important APIs/data structures
- Exported functions include `snd_sbmixer_write()`, `snd_sbmixer_read()`, `snd_sbmixer_new()`, `snd_sbmixer_add_ctl()`, and PM-only `snd_sbmixer_suspend()`/`snd_sbmixer_resume()`.
- Generic control handlers support single-channel, double-channel, SB16 input route, SB Pro capture mux, DT019x capture source, and ALS4000 mono capture route controls.
- Control tables exist for SB2.0, SB Pro/Jazz16, SB16/ALS100/CS5530, DT019x, and ALS4000.
- Saved-register arrays define PM state for each mixer family.

## Control flow
Raw mixer access selects a mixer register through `MIXER_ADDR`, waits briefly, then reads or writes `MIXER_DATA`. `snd_sbmixer_new()` switches on `chip->hardware`, resets the mixer, applies per-family mute/zero initialization values, adds each declared ALSA control, and records the mixer component/name. Control get/put callbacks read current register values under `mixer_lock`, update masked bitfields, and report changes. PM save/restore iterates the relevant register list into or out of `chip->saved_regs`.

## Dependencies
The file depends on SB register definitions and `struct sbmix_elem`/macro encoding from `sound/sb.h`, ALSA control APIs, Linux I/O port access, delays, and `chip->mixer_lock`.

## Integration points
SB card drivers call `snd_sbmixer_new()` after DSP/PCM setup. PCM paths in `sb8_main.c`, `sb16_main.c`, and CSP code also directly read or write mixer registers for stereo, filters, IRQ status, volume mute, DMA setup, and mic AGC. Suspend/resume hooks in card drivers call the PM helpers.

## Risks
Many controls are encoded with bit shifts and masks in `private_value`; mistakes are hard to detect at compile time. ALS4000 support combines a subset of SB16 controls with ALS4000-specific controls and has comments noting uncertain 3D-control semantics. Mixer reset and initialization mute channels, so ordering matters during card probe. Saved register coverage must match real hardware registers to avoid bad resume state.

## Test/build signals
Runtime signals include populated ALSA mixer controls matching the detected hardware, correct `card->mixername`, successful suspend/resume state restoration, and expected capture/playback route behavior. Build signals are exported mixer symbols and PM-only exports when `CONFIG_PM` is enabled.
