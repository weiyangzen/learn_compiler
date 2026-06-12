# Research: sources/linux/sound/soc/ti/sdma-pcm.h

## Purpose
This header declares the TI sDMA PCM platform registration helper and provides a stub when the helper is not enabled.

## Important APIs/Data Structures
The public API is `sdma_pcm_platform_register(struct device *dev, char *txdmachan, char *rxdmachan)`. When `CONFIG_SND_SOC_TI_SDMA_PCM` is disabled, the inline stub returns `-ENODEV`.

## Control Flow
There is no runtime control flow in the header except the compile-time `IS_ENABLED()` branch selecting the real declaration or stub.

## Dependencies
It relies on `struct device` being visible to including source files and on Kconfig symbol `CONFIG_SND_SOC_TI_SDMA_PCM`.

## Integration Points
Listed TI CPU drivers include this header to register DMAengine PCM support without directly depending on the implementation file. The disabled-config return value lets callers fail probe when sDMA support is required.

## Risks
The disabled stub returns `-ENODEV`, so drivers that require sDMA fail to bind if the Kconfig option is missing. The header does not document ownership or expected channel-name ordering beyond parameter names.

## Test/Build Signals
Compile-time selection is the main signal. Runtime confirmation comes from callers successfully registering their PCM platform when the implementation is enabled.
