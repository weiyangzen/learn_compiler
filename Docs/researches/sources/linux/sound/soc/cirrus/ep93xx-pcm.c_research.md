# Research: sources/linux/sound/soc/cirrus/ep93xx-pcm.c

## Purpose
This file provides the Cirrus EP93xx ASoC PCM platform registration helper using the generic DMAengine PCM framework. It defines EP93xx PCM hardware limits and exports a devm-managed registration function for EP93xx DAI drivers.

## Important APIs and Data Structures
`ep93xx_pcm_hardware` is a `struct snd_pcm_hardware` advertising mmap-valid interleaved block-transfer PCM, a 128 KiB maximum buffer, 32-byte minimum periods, 32 KiB maximum periods, 1 to 32 periods, and a FIFO size of 32. `ep93xx_dmaengine_pcm_config` points to that hardware description and preallocates a 128 KiB buffer.

The exported API is `devm_ep93xx_pcm_platform_register(struct device *dev)`, which calls `devm_snd_dmaengine_pcm_register()`.

## Control Flow
There is no runtime PCM callback implementation in this file. Callers invoke `devm_ep93xx_pcm_platform_register()` during their platform probe; the generic DMAengine PCM layer then owns PCM operations using the provided hardware constraints and preallocation size.

## Dependencies
The file depends on Linux platform/device and DMAengine headers, ALSA PCM/ASoC headers, and `sound/dmaengine_pcm.h`. It includes `ep93xx-pcm.h` for the exported function declaration.

## Integration Points
`ep93xx-i2s.c` calls this helper after registering its I2S component and DAI. Kconfig selects `SND_SOC_GENERIC_DMAENGINE_PCM` for the base EP93xx SoC audio symbol, matching this implementation. Other EP93xx audio interfaces could reuse the same exported helper if they provide DMAengine DAI data.

## Risks
All device-specific PCM behavior is delegated to generic DMAengine PCM, so correct DMA channel configuration must come from the DAI/platform environment. The hardware constraints are fixed in this file; any EP93xx variant with different FIFO or buffer limits would need updates here. Because the helper is exported, changes to its semantics affect external EP93xx audio drivers.

## Test and Build Signals
Build signals are successful compilation of `snd-soc-ep93xx.o` and successful linkage from `ep93xx-i2s.o` to `devm_ep93xx_pcm_platform_register()`. Runtime signals include successful DMAengine PCM registration and ALSA PCM devices exposing the expected period and buffer constraints.
