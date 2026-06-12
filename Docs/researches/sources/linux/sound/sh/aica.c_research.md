# Research: sources/linux/sound/sh/aica.c

## Purpose
This file implements the ALSA PCM playback driver for the Sega Dreamcast Yamaha AICA sound processor. It loads firmware into AICA sound RAM, manages the ARM7/SPU control region, and feeds playback data through SuperH DMA.

## Important APIs and Data Structures
- Module parameters `index`, `id`, and `enable` control ALSA card registration and runtime enablement.
- `struct snd_card_aica` from `aica.h` stores the ALSA card, current channel descriptor, substream, period timer, DMA work item, click counters, master volume, and DMA initialization state.
- `snd_pcm_aica_playback_hw` advertises non-interleaved playback with S8, S16_LE, and IMA ADPCM formats, 8 kHz to 48 kHz rates, fixed period size, and the AICA buffer size.
- PCM callbacks are implemented by `snd_aicapcm_pcm_open()`, `close()`, `prepare()`, `trigger()`, `pointer()`, and `sync_stop()`.
- Mixer controls `PCM Playback Volume` and `PCM Playback Switch` are registered through `add_aicamixer_controls()`.

## Control Flow
Module init registers a platform driver, creates a simple platform device with AICA control and RAM resources, then calls `load_aica_firmware()`. Probe allocates an ALSA card, initializes the DMA work item and timer, creates one playback PCM, registers mixer controls, and registers the card. Playback open allocates and initializes an AICA channel descriptor and enables the SPU. Trigger start schedules `spu_dma_work` and a timer; the work item performs an initial full-buffer DMA transfer, starts the AICA channel, then refills periods and calls `snd_pcm_period_elapsed()` on subsequent timer-detected period changes. Trigger stop writes the AICA halt command, while sync-stop deletes the timer and cancels work.

## Dependencies
The driver depends on `aica.h` register constants, SuperH DMA helpers from `<asm/dma.h>`, Dreamcast system ASIC interrupt definitions, firmware loading via `request_firmware("aica_firmware.bin")`, ALSA core/control/PCM APIs, timers, and workqueues.

## Integration Points
The platform device name is `AICA`, matching the platform driver name from `SND_AICA_DRIVER`. The firmware image is declared with `MODULE_FIRMWARE`. ALSA sees a card named `snd_aica` with one playback PCM named `AICA PCM`; hardware interaction goes through SPU MMIO writes and DMA channel 5.

## Risks
The driver uses fixed physical MMIO addresses and legacy DMA APIs, so platform assumptions are strong. Firmware load failure after platform device registration leaves module init returning an error without card registration. Timer and workqueue coordination is sensitive because the timer cannot sleep and work performs DMA plus ALSA period notification. Mixer switch handling is marked TODO and always reports enabled except when asked to halt playback. The pointer callback returns the hardware sample-number register directly, so units must match ALSA expectations.

## Test and Build Signals
Build requires SuperH/Dreamcast support, DMA APIs, and `CONFIG_SND_AICA`. Runtime signals include successful firmware request, ALSA card registration, DMA completion without errors, regular period callbacks during playback, and clean timer/work cancellation on stop or close.
