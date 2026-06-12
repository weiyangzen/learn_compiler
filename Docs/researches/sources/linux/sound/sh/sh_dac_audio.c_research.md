# Research: sources/linux/sound/sh/sh_dac_audio.c

## Purpose
This file implements a simple ALSA playback driver for the SuperH on-chip DAC audio path. It exposes a mono 8 kHz unsigned 8-bit PCM device and emits samples through an hrtimer callback.

## Important APIs and Data Structures
- `struct snd_sh_dac` stores the ALSA card, active substream, hrtimer, sample interval, ring-buffer pointers, period accounting, and platform data.
- `snd_sh_dac_pcm_hw` advertises one-channel U8 playback at 8 kHz with mmap/interleaved support and a 48 KiB managed buffer.
- PCM callbacks include `snd_sh_dac_pcm_open()`, `close()`, `prepare()`, `trigger()`, `copy()`, `fill_silence()`, and `pointer()`.
- `sh_dac_audio_timer()` is the hrtimer callback that writes one sample at a time via `sh_dac_output()`.

## Control Flow
The platform driver binds to `dac_audio`. Probe creates the ALSA card, allocates `struct snd_sh_dac`, initializes the hrtimer and software buffer, creates the playback PCM, and registers the card. Open resets pointers and calls the board-provided `pdata->start()`. User copy or silence writes update `buffer_end` and start the timer if playback was empty. Trigger start starts the timer; trigger stop resets pointers and cancels it. Each timer fire outputs the next byte, advances the period byte counter, calls `snd_pcm_period_elapsed()` after a period, wraps at the runtime buffer end, and stops rescheduling when the buffer is empty.

## Dependencies
The driver depends on ALSA core/PCM APIs, hrtimer support, SuperH DAC helpers from `<cpu/dac.h>`, platform data from `<sound/sh_dac_audio.h>`, and board/platform support such as `mach/hp6xx.h`.

## Integration Points
The platform data supplies `start`, `stop`, `channel`, and `buffer_size` values. The ALSA device is registered under a platform device named `dac_audio`, and actual hardware output is delegated to `sh_dac_output()`.

## Risks
The timer outputs one byte per callback at 8 kHz, so scheduling latency directly affects playback quality. Buffer pointer handling is simple and relies on ALSA callback ordering; underruns set `empty` and stop rescheduling. `buffer_size` uses ALSA frames in one place and byte pointers elsewhere, which is acceptable for U8 mono but fragile if formats are expanded.

## Test and Build Signals
Build requires `CONFIG_SND_SH_DAC_AUDIO` and platform DAC support. Runtime signals are card registration, clean open/close start-stop calls to platform data, stable 8 kHz timer output, period elapsed notifications, and correct underrun recovery when new data is copied.
