# Research: sources/linux/sound/drivers/pcsp/pcsp.h

## Purpose
This header defines shared constants, timing macros, the `struct snd_pcsp` device state, and cross-file prototypes for the ALSA PC speaker driver.

## Important APIs/data structures
- Timing macros derive PC speaker sample rate and hrtimer period from PIT tick rate, divider, and treble setting: `PCSP_RATE()`, `PCSP_PERIOD_NS()`, `PCSP_INDEX_INC()`, and related bounds.
- Buffer limits include `PCSP_MAX_PERIOD_SIZE`, `PCSP_MAX_PERIODS`, and `PCSP_BUFFER_SIZE`.
- `struct snd_pcsp` stores ALSA card/PCM/input pointers, hrtimer, port/IRQ/DMA metadata, playback substream, sample format state, playback/period pointers, timer-active atomic, PIT port state, enable/treble/mixer flags, and locking.
- Prototypes expose `pcsp_do_timer()`, `pcsp_sync_stop()`, `snd_pcsp_new_pcm()`, and `snd_pcsp_new_mixer()`.

## Control flow
The header has no runtime control flow. Its macros are evaluated in PCM setup and hrtimer callbacks to calculate period duration, sample stepping, and supported rates.

## Dependencies
It includes hrtimer, i8253, and timex headers for timer and PIT definitions. It depends on ALSA structure declarations through including C files and exposes the global `pcsp_chip`.

## Integration points
All PCSP implementation files include this header. It is the contract between the platform driver, PCM engine, mixer, and input beep bridge.

## Risks
Many macros reference a local variable named `chip`, so call sites must have that identifier in scope. Rate and period math uses integer division and PIT constants, so small changes can alter supported PCM constraints. The global `pcsp_chip` reinforces single-device assumptions.

## Test/build signals
Build signals include successful macro use in `pcsp_lib.c`, global `pcsp_chip` resolution from `pcsp.c`, and prototype matching across PCSP files. Runtime signals include PCM hardware rates matching `PCSP_DEFAULT_SRATE` and period timing matching `PCSP_PERIOD_NS()`.
