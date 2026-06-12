# Research: sources/linux/sound/soc/tegra/tegra_pcm.c

## Purpose
This file implements common Tegra ASoC PCM helpers backed by dmaengine. It registers PCM platforms, opens and configures DMA channels, exposes a pointer callback, and allocates fixed DMA buffers for Tegra audio components.

## Important APIs/data structures
`tegra_pcm_hardware` defines mmap/interleaved capabilities, period limits, buffer size, and FIFO size. `tegra_dmaengine_pcm_config` supplies the dmaengine PCM registration policy. Exported APIs include `tegra_pcm_platform_register()`, `devm_tegra_pcm_platform_register()`, `tegra_pcm_platform_register_with_chan_names()`, `tegra_pcm_platform_unregister()`, `tegra_pcm_open()`, `tegra_pcm_close()`, `tegra_pcm_hw_params()`, `tegra_pcm_pointer()`, and `tegra_pcm_new()`.

## Control flow
Registration wrappers call standard or devm dmaengine PCM registration. The channel-name variant copies the default config, points DMA at the parent device, and installs caller-provided TX/RX names. `open()` skips DPCM `no_pcm` links, applies hardware constraints, enforces 8-byte period alignment, requests the DAI's named DMA channel, opens dmaengine PCM, and sets a 500 ms wait time. `hw_params()` converts ALSA params to a DMA slave config, fills either destination or source address/width/burst from DAI DMA data, and configures the DMA channel. `new()` chooses the component device or top-level sound card device for legacy IOMMU placement and allocates a write-combined fixed buffer.

## Dependencies
The code depends on ALSA PCM/ASoC, dmaengine PCM, DMA mapping, OF property checks, and DAI-provided `snd_dmaengine_dai_dma_data`.

## Integration points
Tegra CPU DAI drivers use these exported component callbacks or platform registration helpers. `tegra30_i2s.c` specifically uses the channel-name registration path after AHUB FIFO allocation.

## Risks
Missing DAI DMA data can lead to channel request failures. `open()` maps all DMA request failures to `-ENODEV`, hiding specific probe-defer conditions. The legacy IOMMU fallback depends on DT placement. Period/buffer sizes are fixed and may be conservative for modern hardware.

## Test/build signals
Build signals are exported symbol consumers in Tegra audio drivers. Runtime signals include DMA channel request errors, dmaengine open/config errors, buffer allocation failures, and successful PCM mmap playback/capture. Tests should cover normal links, `no_pcm` DPCM links, legacy top-level IOMMU DTs, and both playback and capture DMA addresses.
