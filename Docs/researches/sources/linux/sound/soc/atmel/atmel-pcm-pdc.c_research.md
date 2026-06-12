# Research: sources/linux/sound/soc/atmel/atmel-pcm-pdc.c

## Purpose
This file implements the legacy PDC-based ALSA PCM backend for Atmel SSC audio. It allocates managed DMA buffers, programs SSC PDC current/next transfer registers, handles PDC period interrupts, and reports hardware position.

## Important APIs and Data Structures
The exported API is `atmel_pcm_pdc_platform_register(struct device *dev)`. `struct atmel_runtime_data` stores stream DMA buffer boundaries, period size, next period pointer, and shared `atmel_pcm_dma_params`. Important callbacks are `atmel_pcm_open()`, `.hw_params`, `.prepare`, `.trigger`, `.pointer`, `.hw_free`, and `.pcm_new`.

## Control Flow
Open applies PDC hardware constraints and allocates runtime data. `hw_params` links the CPU DAI DMA params and records DMA buffer geometry. Start trigger loads PDC current and next pointers/counters, enables SSC end interrupts, and enables PDC transfer. The interrupt hook advances circular period pointers on `ENDX`/`ENDBUF`, reloads next registers, and calls `snd_pcm_period_elapsed()`. Stop disables PDC transfer; pointer reads the active PDC pointer and converts it to frames.

## Dependencies
It depends on Atmel PDC and SSC register definitions, ALSA PCM/ASoC component APIs, managed DMA buffers, and shared definitions from `atmel-pcm.h`.

## Integration Points
`atmel_ssc_dai.c` registers this backend when `ssc->pdata->use_dma` is false. The SSC interrupt handler calls the `dma_intr_handler` stored by this file.

## Risks
PDC programming is sensitive to period alignment and `pdc_xfer_size`. The interrupt handler uses a static `count`, shared across streams, only for warning diagnostics. Legacy PDC operation has tighter buffer limits and less DMAEngine abstraction.

## Test and Build Signals
Build signals include export resolution for `atmel_pcm_pdc_platform_register`. Runtime signals include managed 64 KiB buffer allocation, PDC current/next register updates, recurring period interrupts, accurate PCM pointer wraparound, and xrun recovery warnings on buffer underrun/overrun.
