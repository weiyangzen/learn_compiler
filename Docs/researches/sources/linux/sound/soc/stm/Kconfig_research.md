# Research: sources/linux/sound/soc/stm/Kconfig

## Purpose
This Kconfig fragment declares STM32 ASoC drivers for SAI, I2S, SPDIFRX, and DFSDM audio capture.

## Important APIs/Data Structures
- `SND_SOC_STM32_SAI` enables the Serial Audio Interface driver and selects DMAengine PCM, REGMAP MMIO, and IEC958 PCM support.
- `SND_SOC_STM32_I2S` enables the SPI/I2S block driver and selects DMAengine PCM plus REGMAP MMIO.
- `SND_SOC_STM32_SPDIFRX` enables the S/PDIF receiver and selects DMAengine PCM, REGMAP MMIO, and generic S/PDIF support.
- `SND_SOC_STM32_DFSDM` enables DFSDM digital microphone capture and selects DMAengine PCM, DMIC, and IIO callback buffer support.

## Control Flow
Each tristate controls the corresponding objects in the STM Makefile. The options are available for STM32 OF platforms or compile testing, except DFSDM, which depends on `ARCH_STM32 || COMPILE_TEST`, `SND_SOC`, and `STM32_DFSDM_ADC`.

## Dependencies
All entries require ASoC. SAI and I2S require common clock support. DFSDM requires the STM32 DFSDM ADC/IIO provider and IIO callback buffers.

## Integration Points
The symbols are consumed by `sources/linux/sound/soc/stm/Makefile` to build `stm32_sai`, `stm32_sai_sub`, `stm32_i2s`, `stm32_spdifrx`, and `stm32_adfsdm`.

## Risks
SAI builds both parent and sub-block objects under one symbol, so partial parent/sub support cannot be selected independently. DFSDM depends on an IIO ADC provider, so ASoC build success does not guarantee runtime probe without the IIO side.

## Test/Build Signals
Compile-test all four symbols as modules and built-ins. Defconfig-style testing should verify selected helper subsystems are pulled in and no missing symbols remain for REGMAP, DMAengine PCM, S/PDIF, DMIC, or IIO callback buffers.
