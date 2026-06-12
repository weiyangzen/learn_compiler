# Research: sources/linux/sound/soc/samsung/dmaengine.c

## Purpose
This file implements a small Samsung-specific wrapper around `devm_snd_dmaengine_pcm_register`. It centralizes dmaengine PCM configuration for Samsung ASoC controller drivers.

## Important APIs/data structures
`samsung_asoc_dma_platform_register` allocates a `struct snd_dmaengine_pcm_config`, fills `prepare_slave_config`, optional compatibility filter, optional DMA device, and playback/capture channel names, then registers a managed dmaengine PCM with `SND_DMAENGINE_PCM_FLAG_COMPAT`. The symbol is exported GPL-only.

## Control flow
Controller probe code calls the helper after preparing DAI DMA metadata. The helper allocates managed memory, initializes the config, assigns channel names by stream index, and returns the result of `devm_snd_dmaengine_pcm_register`.

## Dependencies
Dependencies include ASoC, PCM core, dmaengine PCM helpers, managed allocation, and the declaration in `dma.h`.

## Integration points
Used by Samsung I2S for primary and secondary DAI DMA devices, Samsung PCM for both playback/capture, and Samsung S/PDIF for playback. The `dma_dev` parameter allows the secondary I2S platform device to use the primary controller as DMA device.

## Risks
The helper does not validate channel-name combinations or DMA metadata; bad inputs fail later during PCM open or DMA channel request. The compatibility flag supports legacy filter-based DMA but can hide platform-data reliance.

## Test/build signals
Build signals include no unresolved `samsung_asoc_dma_platform_register` users. Runtime signals are successful PCM platform registration and functioning DMA channel acquisition for `tx`, `rx`, `tx-sec`, or platform-data-filtered channels.
