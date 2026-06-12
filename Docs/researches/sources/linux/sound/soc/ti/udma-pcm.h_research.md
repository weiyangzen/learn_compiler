# Research: sources/linux/sound/soc/ti/udma-pcm.h

## Purpose
This header declares the TI UDMA PCM platform registration helper and provides a disabled-config stub.

## Important APIs/Data Structures
The public API is `udma_pcm_platform_register(struct device *dev)`. When `CONFIG_SND_SOC_TI_UDMA_PCM` is disabled, the inline stub returns 0 rather than an error.

## Control Flow
The only control flow is compile-time selection using `IS_ENABLED(CONFIG_SND_SOC_TI_UDMA_PCM)`.

## Dependencies
The header depends on `struct device` visibility from including files and on the Kconfig symbol selecting the implementation.

## Integration Points
UDMA-capable ASoC drivers can include this header and call the helper without open-coding DMAengine PCM registration. The stub behavior allows callers to proceed when UDMA PCM support is compiled out, unlike the sDMA stub.

## Risks
Returning success from the disabled stub can hide missing PCM registration if a caller assumes the platform was created. The header does not expose channel customization.

## Test/Build Signals
Compile-time selection validates the symbol path. Runtime confirmation requires a caller to verify that a DMAengine PCM platform exists when UDMA support is enabled.
