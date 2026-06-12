# Research: sources/linux/sound/soc/stm/Makefile

## Purpose
This Makefile maps STM32 ASoC Kconfig symbols to their driver objects.

## Important APIs/Data Structures
- `snd-soc-stm32-sai-sub-y := stm32_sai_sub.o` and `snd-soc-stm32-sai-y := stm32_sai.o` build the SAI sub-block and parent drivers under `CONFIG_SND_SOC_STM32_SAI`.
- `snd-soc-stm32-i2s-y := stm32_i2s.o` builds the I2S driver.
- `snd-soc-stm32-spdifrx-y := stm32_spdifrx.o` builds the S/PDIF receiver.
- `obj-$(CONFIG_SND_SOC_STM32_DFSDM) += stm32_adfsdm.o` builds DFSDM directly.

## Control Flow
The kernel build system includes each object or composite object when the corresponding config is enabled. SAI intentionally emits two objects for one config symbol.

## Dependencies
Build dependencies and helper selections are defined in `Kconfig`; this file only handles object inclusion.

## Integration Points
It connects STM32 ASoC Kconfig options to platform driver source files. The SAI parent and sub-block objects must both be present for complete SAI functionality.

## Risks
SAI parent and sub-block compile together, so an error in one breaks the whole SAI option. DFSDM is a direct object rather than a composite name, so its module name differs from the `snd-soc-*` naming pattern used by SAI/I2S/SPDIFRX.

## Test/Build Signals
Build each STM32 symbol as `m` and confirm the expected modules/objects are produced, including both SAI objects under `CONFIG_SND_SOC_STM32_SAI`.
