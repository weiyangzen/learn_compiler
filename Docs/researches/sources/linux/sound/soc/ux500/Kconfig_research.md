# Research: sources/linux/sound/soc/ux500/Kconfig

## Purpose

`Kconfig` defines the ALSA SoC configuration switches for ST-Ericsson Ux500 audio support. It controls whether the common Ux500 ASoC family, MSP I2S platform driver, DMA platform support, and MOP500/AB8500 machine driver are available.

## Important APIs/Data Structures

- `SND_SOC_UX500` is the menuconfig root for Ux500 ASoC support and depends on `SND_SOC` and `MFD_DB8500_PRCMU`.
- `SND_SOC_UX500_PLAT_MSP_I2S` is a hidden tristate for the MSP I2S DAI platform code.
- `SND_SOC_UX500_PLAT_DMA` enables the dmaengine PCM platform and selects `SND_SOC_GENERIC_DMAENGINE_PCM`.
- `SND_SOC_UX500_MACH_MOP500` enables the MOP500 machine driver, depends on AB8500 core/GPADC and Ux500 SoC support, and selects the AB8500 codec plus both Ux500 platform pieces.

## Control Flow

There is no runtime control flow. Kconfig selection controls which objects the Makefile builds. Selecting the MOP500 machine option automatically brings in the MSP I2S DAI driver, Ux500 DMA platform registration, and AB8500 codec support.

## Dependencies

The configuration depends on the ALSA SoC framework, DB8500 PRCMU MFD support, AB8500 support for the machine driver, and the generic dmaengine PCM framework for DMA-backed PCM streams.

## Integration Points

This file feeds `sound/soc/ux500/Makefile`. It also expresses integration with AB8500 codec code outside this directory and PRCMU power/QoS services used by `ux500_msp_dai.c`.

## Risks

The hidden MSP I2S option is selected by the machine driver; enabling only the DMA platform does not necessarily build a usable sound card. Missing AB8500 or PRCMU dependencies prevent MOP500 from appearing. As a legacy platform, build coverage depends on architecture and board configurations that still select these symbols.

## Test/Build Signals

Expected build signals are object generation for `snd-soc-ux500-plat-msp-i2s`, `snd-soc-ux500-plat-dma`, and `snd-soc-ux500-mach-mop500` when their symbols are enabled. Kconfig validation should show `SND_SOC_GENERIC_DMAENGINE_PCM` selected by DMA support and `SND_SOC_AB8500_CODEC` selected by the MOP500 machine option.
