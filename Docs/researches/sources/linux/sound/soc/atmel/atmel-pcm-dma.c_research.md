# Research: sources/linux/sound/soc/atmel/atmel-pcm-dma.c

## Purpose
This file provides the DMAEngine PCM backend for Atmel SSC audio. It converts ALSA hw_params into DMA slave configuration and supplies an SSC interrupt hook for DMA-backed underrun/overrun handling.

## Important APIs and Data Structures
The key exported API is `atmel_pcm_dma_platform_register(struct device *dev)`. Important internals are `atmel_pcm_dma_hardware`, `atmel_pcm_dma_irq()`, `atmel_pcm_configure_dma()`, and `atmel_dmaengine_pcm_config`.

## Control Flow
When registered, `devm_snd_dmaengine_pcm_register()` installs a PCM backend with the declared hardware constraints. During hw_params, `atmel_pcm_configure_dma()` retrieves the SSC stream parameters from the CPU DAI, converts ALSA params to `dma_slave_config`, fills source and destination addresses for `SSC_RHR` and `SSC_THR`, sets burst sizes, and stores `atmel_pcm_dma_irq()` in the shared DMA params. The SSC DAI interrupt handler later invokes this hook on error bits; the hook logs underrun/overrun, disables the SSC direction, stops the PCM with xrun, and drains status.

## Dependencies
It depends on ALSA DMAEngine PCM, Linux DMAEngine, Atmel SSC register definitions, and the shared structs/accessors from `atmel-pcm.h`.

## Integration Points
`atmel_ssc_dai.c` calls `atmel_pcm_dma_platform_register()` from `asoc_ssc_init()` when `ssc->pdata->use_dma` is true. The shared `atmel_pcm_dma_params` object links CPU DAI, SSC registers, and this PCM backend.

## Risks
The interrupt hook handles only SSC error status; normal period completion is left to DMAEngine. Incorrect `pdc_xfer_size` or SSC params from the DAI would corrupt DMA configuration. The hardware limits are broad and depend on the DMA controller honoring segment limits.

## Test and Build Signals
Build signals include export resolution for `atmel_pcm_dma_platform_register`. Runtime signals include DMA channel setup by DMAEngine, correct FIFO addresses in slave config, period completion from DMAEngine, and xrun handling when SSC error bits occur.
