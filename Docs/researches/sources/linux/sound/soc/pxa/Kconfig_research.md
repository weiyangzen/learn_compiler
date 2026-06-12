# Research: sources/linux/sound/soc/pxa/Kconfig

## Purpose
This Kconfig file defines the PXA/MMP ASoC configuration menu, including PXA2xx AC97/I2S/SSP support, MMP SSPA support, and the Sharp Zaurus Spitz machine driver.

## Important APIs/data structures
Symbols include `SND_PXA2XX_SOC`, `SND_PXA2XX_SOC_AC97`, `SND_PXA2XX_SOC_I2S`, `SND_PXA_SOC_SSP`, `SND_MMP_SOC_SSPA`, `SND_PXA2XX_SOC_SPITZ`, and `SND_PXA910_SOC`. Several symbols select common PXA2xx library or codec dependencies.

## Control flow
The menu exposes base PXA2xx SoC audio first, then interface-specific drivers and machine drivers depending on platform and codec prerequisites.

## Dependencies
Dependencies include `ARCH_PXA`, `ARCH_MMP`, `GPIOLIB_LEGACY`, `PXA_SHARP_Cxx00`, `I2C`, and AC97 bus configuration. `SND_MMP_SOC_SSPA` selects generic dmaengine PCM.

## Integration points
The symbols directly control `sources/linux/sound/soc/pxa/Makefile` object selection for CPU DAIs, PCM platform, and machine drivers.

## Risks
Some options are architecture-specific rather than broadly compile-testable. AC97 requires `AC97_BUS=n` and selects `AC97_BUS_NEW`, which can conflict with legacy AC97 configuration choices.

## Test/build signals
Build tests should verify each symbol maps to its object target and selected library dependencies are available for PXA2xx PCM and AC97 helpers.
