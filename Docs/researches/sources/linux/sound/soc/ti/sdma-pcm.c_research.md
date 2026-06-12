# Research: sources/linux/sound/soc/ti/sdma-pcm.c

## Purpose
This file provides a reusable TI sDMA PCM platform registration helper for ASoC CPU drivers. It wraps `devm_snd_dmaengine_pcm_register()` with common PCM hardware limits and optional custom DMA channel names.

## Important APIs/Data Structures
`sdma_pcm_hardware` defines mmap, pause/resume, no-period-wakeup, interleaved access, 32-byte minimum periods, 64 KiB maximum period bytes, 128 KiB maximum buffer, and 2 to 255 periods. `sdma_dmaengine_pcm_config` points at that hardware profile and uses `snd_dmaengine_pcm_prepare_slave_config`. The exported API is `sdma_pcm_platform_register()`.

## Control Flow
If both channel names are NULL, the function registers the standard config directly, relying on standard `tx`/`rx` names. Otherwise it allocates a per-device config copy, handles one-direction-only registration by setting `SND_DMAENGINE_PCM_FLAG_HALF_DUPLEX`, normalizes a receive-only name into channel slot 0, fills channel names, and registers the PCM platform.

## Dependencies
The file depends on ASoC, PCM, DMAengine PCM, device-managed allocation, and its public header `sdma-pcm.h`.

## Integration Points
OMAP McBSP, McPDM, DMIC, and HDMI drivers call this helper with channel names such as `tx`, `rx`, `dn_link`, `up_link`, and `audio_tx`. It is exported with `EXPORT_SYMBOL_GPL`.

## Risks
Half-duplex receive-only registration reassigns the receive channel to `chan_names[0]`, which must match DMAengine PCM expectations. The fixed buffer limits may not suit all hardware users. Missing config allocation returns `-ENOMEM`.

## Test/Build Signals
Build confirms the exported helper is available when referenced. Runtime signals are mostly indirect: successful CPU DAI probe should create a DMAengine PCM platform with the expected channel names and hardware constraints.
