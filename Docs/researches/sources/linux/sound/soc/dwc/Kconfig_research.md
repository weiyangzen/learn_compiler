# Research: sources/linux/sound/soc/dwc/Kconfig

## Purpose
This Kconfig fragment defines build-time options for Synopsys DesignWare I2S ASoC support and its optional PIO PCM extension.

## Important APIs and Data Structures
`SND_DESIGNWARE_I2S` is a tristate option for the core DesignWare I2S driver. It depends on `HAVE_CLK` and selects `SND_SOC_GENERIC_DMAENGINE_PCM`.

`SND_DESIGNWARE_PCM` is a bool option for a custom PIO PCM implementation. It depends on `SND_DESIGNWARE_I2S` and is intended for I2S instances without DMA support.

## Control Flow
The menu groups these options under `DesignWare`. Selecting the core option enables compilation of the platform/DAI driver. Selecting the PCM extension changes the compiled object composition and enables PIO helper declarations/definitions in the local driver code.

## Dependencies
The core driver requires clock framework support. The PIO extension requires the core DesignWare I2S driver. Generic DMAEngine PCM is selected for the core path even though the optional PIO implementation can be used on IRQ-driven non-DMA hardware.

## Integration Points
This file feeds `sources/linux/sound/soc/dwc/Makefile` through `CONFIG_SND_DESIGNWARE_I2S` and `CONFIG_SND_DESIGNWARE_PCM`. It also controls whether `local.h` exposes real PIO registration/transfer functions or inline stubs.

## Risks
The PIO extension is a bool rather than tristate, so it is compiled into the same module/object composition selected by the core driver. Enabling only the core option assumes either DMA registration is possible or platform-specific code provides another PCM path.

## Test and Build Signals
Expected build signals are `CONFIG_SND_DESIGNWARE_I2S=y/m` producing `designware_i2s.o`, and `CONFIG_SND_DESIGNWARE_PCM=y` adding the PIO PCM object. Kconfig dependency tests should verify that `SND_DESIGNWARE_PCM` is unavailable when the core option is disabled.
