# Research: sources/linux/sound/soc/ti/udma-pcm.c

## Purpose
This file provides a minimal TI UDMA PCM platform registration helper for ASoC drivers. It defines broad DMAengine PCM hardware limits suitable for UDMA and exports a single registration function.

## Important APIs/Data Structures
`udma_pcm_hardware` enables mmap, pause/resume, no-period-wakeup, and interleaved access. It allows 32-byte minimum periods, 64 KiB maximum periods, `SIZE_MAX` buffer bytes, two minimum periods, and `UINT_MAX` maximum periods. `udma_dmaengine_pcm_config` supplies the hardware profile and standard slave config preparation. `udma_pcm_platform_register()` is exported.

## Control Flow
The helper simply calls `devm_snd_dmaengine_pcm_register(dev, &udma_dmaengine_pcm_config, 0)`. There is no channel-name customization or half-duplex handling in this implementation.

## Dependencies
It depends on ASoC, PCM, DMAengine PCM, and the public `udma-pcm.h` header.

## Integration Points
The file is a reusable platform helper for TI UDMA-backed ASoC users. In the listed subset, it stands alongside the more featureful sDMA helper but is not called by the other listed TI files.

## Risks
Very large buffer/period count limits rely on downstream constraints to prevent impractical allocations. The helper assumes standard DMA channel naming because it passes no custom channel names.

## Test/Build Signals
Build confirms `udma_pcm_platform_register()` exports correctly. Runtime validation is successful DMAengine PCM platform registration by a UDMA-capable caller.
