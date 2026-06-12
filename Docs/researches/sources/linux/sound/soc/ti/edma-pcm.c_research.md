# Research: sources/linux/sound/soc/ti/edma-pcm.c

## Purpose
This file implements a small TI eDMA PCM platform registration helper for ASoC drivers. It wraps generic dmaengine PCM with TI eDMA-oriented hardware limits and optional legacy channel-name setup.

## Important APIs/data structures
`edma_pcm_hardware` describes mmap, pause/resume, no-period-wakeup, interleaved support, 128 KiB maximum buffer, 32-byte minimum period, 64 KiB maximum period, and 2 to 19 periods. `edma_dmaengine_pcm_config` points at those limits, uses `snd_dmaengine_pcm_prepare_slave_config`, and preallocates 128 KiB. The exported API is `edma_pcm_platform_register()`.

## Control flow
If the device has an OF node, registration directly calls `devm_snd_dmaengine_pcm_register()` with the static config and lets DMA channel matching use DT. For non-DT legacy devices, it allocates a per-device config, copies defaults, fills channel names `tx` and `rx`, and registers the devm dmaengine PCM platform.

## Dependencies
The file depends on ALSA PCM/ASoC, dmaengine PCM, devm allocation, and the generic dmaengine PCM framework selected by Kconfig.

## Integration points
`davinci-i2s.c` and `davinci-mcasp.c` call `edma_pcm_platform_register()` when the CPU DAI should use the eDMA backend. Kconfig symbol `SND_SOC_TI_EDMA_PCM` builds this helper and is selected by DaVinci ASP/McASP support.

## Risks
The helper assumes channel names `tx` and `rx` for legacy non-OF platforms. OF platforms must provide valid DMA specifiers because no channel names are injected. The period count limit mirrors the eDMA dmaengine driver and may need updates if that backend changes.

## Test/build signals
Build signals include exported symbol resolution from DaVinci drivers. Runtime signals are failures from `devm_snd_dmaengine_pcm_register()` or allocation failure in non-OF mode. Tests should open playback and capture streams through eDMA-backed DAIs and verify period/buffer constraints exposed to userspace.
