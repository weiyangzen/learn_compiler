# Research: sources/linux/sound/soc/img/Kconfig

## Purpose
This Kconfig fragment exposes Imagination Technologies ASoC controller and codec drivers.

## Important APIs/Data Structures
The symbols are `SND_SOC_IMG_I2S_IN`, `SND_SOC_IMG_I2S_OUT`, `SND_SOC_IMG_PARALLEL_OUT`, `SND_SOC_IMG_SPDIF_IN`, `SND_SOC_IMG_SPDIF_OUT`, and `SND_SOC_IMG_PISTACHIO_INTERNAL_DAC`. The submenu depends on `MIPS || COMPILE_TEST`; all controller drivers select `SND_SOC_GENERIC_DMAENGINE_PCM`.

## Control Flow
Kconfig enters an Imagination Technologies menu, gates visibility by architecture or compile-test, declares six tristate options, and closes the menu.

## Dependencies
The controller symbols depend on generic dmaengine PCM through `select`. The DAC symbol does not select dmaengine because it is a codec component rather than a DMA-backed CPU DAI.

## Integration Points
The adjacent Makefile maps each config symbol to the matching object file. These options integrate IMG I2S, parallel, SPDIF, and Pistachio DAC drivers into the ASoC build.

## Risks
Runtime requirements such as clocks, resets, regulators, and syscon phandles are not expressed in Kconfig. The menu-level MIPS/COMPILE_TEST guard is broad and does not guarantee runtime suitability.

## Test/Build Signals
Menuconfig should show the options only under the dependency guard. Enabling each symbol should compile the corresponding object, and controller options should also enable generic dmaengine PCM.
