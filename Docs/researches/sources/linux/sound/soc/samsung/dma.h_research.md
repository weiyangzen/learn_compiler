# Research: sources/linux/sound/soc/samsung/dma.h

## Purpose
This header declares the Samsung ASoC dmaengine registration helper shared by Samsung controller drivers.

## Important APIs/data structures
The sole API is `samsung_asoc_dma_platform_register(struct device *dev, dma_filter_fn filter, const char *tx, const char *rx, struct device *dma_dev)`. The comments specify that `tx` and `rx` may be NULL when channel names are the default `tx` and `rx`; otherwise the caller passes explicit names.

## Control flow
There is no runtime flow in the header. Controller probe functions call the exported helper in `dmaengine.c` after preparing `snd_dmaengine_dai_dma_data`.

## Dependencies
It includes `<sound/dmaengine_pcm.h>` for `dma_filter_fn` and dmaengine PCM types. It also relies on the implementation in `dmaengine.c` being built and exported when Samsung ASoC controller drivers are linked.

## Integration points
`i2s.c`, `pcm.c`, and `spdif.c` include this header to register their DMA platform support through a common wrapper instead of hand-building `snd_dmaengine_pcm_config`.

## Risks
The helper declaration hides the exact dmaengine flags used by the implementation. Callers must still set their DAI DMA addresses, widths, channel names, and optional filter data consistently before registration.

## Test/build signals
Successful compilation of Samsung I2S, PCM, and S/PDIF drivers verifies the declaration/export match. Runtime signals include successful dmaengine PCM registration and channel resolution for default or explicitly named TX/RX DMA channels.
