# Research: sources/linux/sound/soc/spear/spear_pcm.c

## Purpose
This file provides a shared SPEAr PCM DMAengine registration helper and default hardware constraints.

## Important APIs/Data Structures
`spear_pcm_hardware` defines interleaved/block/MMAP/pause/resume capabilities, 16 KiB max buffer, fixed 2 KiB periods, 1 to 8 periods, and zero FIFO size. `spear_dmaengine_pcm_config` wraps that hardware profile. The exported API is `devm_spear_pcm_platform_register`.

## Control Flow
The helper copies the default config into the caller-provided config, installs the platform DMA filter, and calls `devm_snd_dmaengine_pcm_register` with `SND_DMAENGINE_PCM_FLAG_NO_DT` and `SND_DMAENGINE_PCM_FLAG_COMPAT`.

## Dependencies
It depends on DMAengine PCM, SPEAr DMA filtering, platform devices, and ASoC PCM infrastructure.

## Integration Points
SPEAr SPDIF input and output drivers call this helper after registering their DAI/component.

## Risks
Hardware constraints are fixed and may not fit every SPEAr audio block. The helper is platform-data oriented and disables DT DMA lookup through `NO_DT`.

## Test/Build Signals
Build with `CONFIG_SND_SPEAR_SOC`. Runtime validation is successful DMA channel selection through the platform filter and stable playback/capture with the fixed period constraints.
