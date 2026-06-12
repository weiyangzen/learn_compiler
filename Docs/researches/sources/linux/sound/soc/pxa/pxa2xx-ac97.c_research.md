# Research: sources/linux/sound/soc/pxa/pxa2xx-ac97.c

## Purpose
This file implements the PXA2xx AC97 ASoC CPU/component driver. It registers an AC97 controller, exposes hifi/aux/mic DAIs, assigns DMA parameters to AC97 FIFO registers, and delegates low-level reset and bus operations to the PXA2xx AC97 library.

## Important APIs/data structures
`pxa2xx_ac97_ops` implements read, write, warm reset, and cold reset for the new AC97 controller API. Three DAI drivers expose stereo hifi, mono aux, and mono mic capture. Static `snd_dmaengine_dai_dma_data` structures describe FIFO address width, maxburst, and DMA channel names.

## Control flow
Probe rejects non-singleton platform IDs, reads the MMIO resource start, fills DMA FIFO addresses for PCM/MODEM/MIC registers, probes the hardware library, registers an AC97 controller, stores it as drvdata, and registers the ASoC component/DAIs. Startup callbacks select DMA data per stream and DAI type. Remove unregisters the AC97 controller and removes hardware state; PM calls delegate to AC97 hardware suspend/resume helpers.

## Dependencies
Dependencies include AC97 controller APIs, PXA2xx AC97 library, PXA2xx PCM library callbacks, dmaengine PCM, platform resources, and OF match support.

## Integration points
OF compatibles include `marvell,pxa250-ac97`, `marvell,pxa270-ac97`, and `marvell,pxa300-ac97`. The platform-driver name is `pxa2xx-ac97`, and the component uses PXA2xx PCM callbacks.

## Risks
Only one physical AC97 port is allowed. Mic DAI rejects playback. DMA addresses are derived from the MMIO resource start and must match hardware FIFO offsets. AC97 bus configuration requires the Kconfig-selected new AC97 bus path.

## Test/build signals
Build requires PXA2xx AC97 and PCM libraries. Runtime tests should verify controller registration, codec reset/read/write, stereo/aux/mic DMA channel selection, singleton platform ID enforcement, and suspend/resume.
