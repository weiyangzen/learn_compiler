# Research: sources/linux/sound/soc/ti/edma-pcm.h

## Purpose
This header declares the TI eDMA PCM platform registration helper and provides a stub when the helper is not enabled.

## Important APIs/data structures
The public API is `edma_pcm_platform_register(struct device *dev)`. When `CONFIG_SND_SOC_TI_EDMA_PCM` is enabled, the real function is provided by `edma-pcm.c`. Otherwise, a static inline stub returns 0.

## Control flow
The header's conditional compilation controls whether callers link to the real eDMA PCM helper or compile against a no-op. This lets CPU DAI code compile in configurations where eDMA support is absent, assuming another DMA backend or configuration path is used.

## Dependencies
The header requires `struct device` to be declared by the including file. It depends on Kconfig symbol `CONFIG_SND_SOC_TI_EDMA_PCM` for selecting the real or stub implementation.

## Integration points
DaVinci ASP and McASP drivers include this header and call `edma_pcm_platform_register()` during probe. Kconfig selects `SND_SOC_TI_EDMA_PCM` for those drivers when eDMA support is required.

## Risks
The stub returning success can hide missing PCM registration if a caller expects eDMA to be active but the Kconfig symbol is disabled. Drivers using multiple DMA backend choices must ensure the selected backend is actually registered.

## Test/build signals
Build testing should cover configurations with and without `SND_SOC_TI_EDMA_PCM`. Runtime validation in enabled builds is successful PCM device creation; in disabled builds, callers should still have an alternate PCM backend or should not rely on eDMA streams.
