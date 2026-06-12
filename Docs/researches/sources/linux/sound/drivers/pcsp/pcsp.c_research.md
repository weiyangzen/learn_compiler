# Research: sources/linux/sound/drivers/pcsp/pcsp.c

## Purpose
This file is the main platform driver for the ALSA PC speaker sound device. It registers against the `pcspkr` platform device, initializes the global PC speaker chip state, creates the ALSA card, optional PCM playback device, mixer controls, input beep device, and handles suspend/shutdown stop behavior.

## Important APIs/data structures
- Global `struct snd_pcsp pcsp_chip` is the shared device state for all PCSP files.
- Module parameters `index`, `id`, `enable`, and `nopcm` control card registration and PCM availability.
- `snd_pcsp_create()` initializes timing limits, treble settings, playback pointers, atomics, speaker enable state, and port metadata.
- `snd_card_pcsp_probe()` creates the ALSA card and calls `snd_pcsp_new_pcm()` and `snd_pcsp_new_mixer()`.
- `pcsp_probe()` initializes the input device and ALSA card for the platform device.

## Control flow
Module init returns `-ENODEV` when disabled, otherwise registers the platform driver. Probe first registers the input beeper interface, then initializes hrtimer state, creates the ALSA card, checks whether timer resolution allows PCM, creates PCM unless `nopcm`, creates mixer controls, names/registers the card, installs private cleanup, and stores drvdata. Suspend and shutdown call `pcsp_stop_beep()`, which synchronously stops PCM playback and disables the legacy beep.

## Dependencies
The file depends on platform-device APIs, ALSA card/initval/PCM APIs, Linux input support, hrtimer resolution, debug page allocation checks, and PCSP helpers from `pcsp.h` and `pcsp_input.h`.

## Integration points
It binds to the `pcspkr` platform device alias. It integrates with `pcsp_lib.c` for PCM playback, `pcsp_mixer.c` for mixer controls, and `pcsp_input.c` for bell/tone input events.

## Risks
The driver uses one global `pcsp_chip` and only accepts device number zero. PCM capability is disabled if hrtimer resolution is too coarse, changing runtime behavior while still allowing beeps. Cleanup is split between devm-managed ALSA card lifetime and platform shutdown/suspend paths, so stop functions must remain idempotent.

## Test/build signals
Runtime signals include binding to `platform:pcspkr`, input device creation, ALSA card named `pcsp`, optional `pcspeaker` PCM creation, mixer creation, warning under `CONFIG_DEBUG_PAGEALLOC`, and speaker silence on suspend/shutdown/remove.
