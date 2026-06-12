# Research: sources/linux/sound/soc/fsl/Kconfig

## Purpose
This Kconfig fragment defines Freescale/NXP ASoC platform, CPU DAI, DMA, utility, and machine-driver options for PowerPC MPC/P-series and i.MX audio systems.

## Important APIs and Data Structures
Common SoC driver options include `SND_SOC_FSL_ASRC`, `SND_SOC_FSL_SAI`, `SND_SOC_FSL_MQS`, `SND_SOC_FSL_AUDMIX`, `SND_SOC_FSL_SSI`, `SND_SOC_FSL_SPDIF`, `SND_SOC_FSL_ESAI`, `SND_SOC_FSL_MICFIL`, `SND_SOC_FSL_EASRC`, `SND_SOC_FSL_XCVR`, `SND_SOC_FSL_AUD2HTX`, `SND_SOC_FSL_UTILS`, `SND_SOC_FSL_RPMSG`, and `SND_SOC_FSL_LPC3XXX`.

Common support symbols include `SND_SOC_IMX_PCM_DMA`, `SND_SOC_IMX_AUDIO_RPMSG`, `SND_SOC_IMX_PCM_RPMSG`, `SND_SOC_IMX_AUDMUX`, `SND_POWERPC_SOC`, and `SND_IMX_SOC`.

PowerPC machine options include `SND_SOC_P1022_DS`, `SND_SOC_P1022_RDK`, `SND_SOC_MPC5200_I2S`, `SND_SOC_MPC5200_AC97`, `SND_MPC52xx_SOC_PCM030`, and `SND_MPC52xx_SOC_EFIKA`. i.MX machine options include `SND_SOC_EUKREA_TLV320`, `SND_SOC_IMX_ES8328`, `SND_SOC_IMX_SGTL5000`, `SND_SOC_FSL_ASOC_CARD`, `SND_SOC_IMX_AUDMIX`, `SND_SOC_IMX_HDMI`, `SND_SOC_IMX_RPMSG`, and `SND_SOC_IMX_CARD`.

## Control Flow
The file first exposes common Freescale CPU audio blocks, then gates PowerPC board options behind `SND_POWERPC_SOC`, and i.MX board options behind `SND_IMX_SOC`. Each option declares dependencies and selects lower-level CPU DAI, PCM, codec, utility, DMA, or helper symbols needed by its driver.

## Dependencies
Dependencies span SoC architecture symbols, `COMPILE_TEST`, DMA availability, OF, I2C/SPI, RPMSG, COMMON_CLK, AC97 constraints, specific board symbols, and interrupt controller/FIQ availability. Several options select `REGMAP_MMIO`, `SND_SOC_GENERIC_DMAENGINE_PCM`, `SND_SOC_IMX_PCM_DMA`, or specific codec drivers.

## Integration Points
This file drives `sources/linux/sound/soc/fsl/Makefile` object selection. It also establishes implicit integration contracts: machine drivers select the codec and CPU-interface drivers they need, while common CPU-interface options select PCM/DMA/utilities.

## Risks
Large select chains can enable substantial driver sets when a machine driver is chosen. Some options are intended mostly for out-of-tree consumers but remain user-visible. Legacy board options depend on old platform and machine symbols. The `SND_SOC_IMX_PCM_FIQ` default is conditional on SSI/SPDIF module state and interrupt controller symbols, so build combinations can differ by architecture.

## Test and Build Signals
Useful build checks include enabling representative common drivers, one PowerPC machine driver, and one i.MX machine driver. Dependency tests should confirm that board options disappear outside their architecture gates and that selected codec/PCM/DMA symbols match Makefile object generation.
