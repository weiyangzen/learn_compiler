# Research: sources/linux/sound/soc/ti/Kconfig

## Purpose
This Kconfig file defines the Texas Instruments ASoC build options for PCM DMA backends, CPU DAI drivers, and board machine drivers.

## Important APIs/data structures
The main symbols are `SND_SOC_TI_EDMA_PCM`, `SND_SOC_TI_SDMA_PCM`, `SND_SOC_TI_UDMA_PCM`, CPU DAI symbols such as `SND_SOC_DAVINCI_ASP` and `SND_SOC_DAVINCI_MCASP`, and board symbols such as `SND_SOC_OMAP_AMS_DELTA`, `SND_SOC_DAVINCI_EVM`, and `SND_SOC_J721E_EVM`. The symbols select codec and DMA helper dependencies used by the corresponding source files.

## Control flow
Kconfig has declarative dependency flow. The Texas Instruments menu is visible when at least one relevant DMA option or `COMPILE_TEST` is available. Enabling a CPU DAI symbol selects the correct generic dmaengine PCM wrapper. Enabling a board driver selects the CPU DAI and codec drivers required for that machine.

## Dependencies
Top-level visibility depends on `DMA_OMAP`, `TI_EDMA`, `TI_K3_UDMA`, or `COMPILE_TEST`. Individual symbols depend on platform architecture, clock, I2C, GPIO, MFD, or display subsystem symbols depending on hardware. DMA PCM symbols select `SND_SOC_GENERIC_DMAENGINE_PCM`.

## Integration points
`Makefile` maps these symbols to objects. `SND_SOC_DAVINCI_ASP` builds `davinci-i2s.o`; `SND_SOC_DAVINCI_MCASP` builds `davinci-mcasp.o`; `SND_SOC_TI_EDMA_PCM` builds `edma-pcm.o`; `SND_SOC_OMAP_AMS_DELTA` builds `ams-delta.o`; and `SND_SOC_DAVINCI_EVM` builds `davinci-evm.o`.

## Risks
Boolean precedence in expressions such as `ARCH_OMAP4 || SOC_OMAP5 || COMPILE_TEST && COMMON_CLK` relies on Kconfig parsing and can surprise readers. Board drivers may select codec drivers but still require correct DT or platform data. Hidden tristate DMA helpers must be selected by a visible driver.

## Test/build signals
Build signals are generated `.config` combinations and object inclusion through `sound/soc/ti/Makefile`. Useful tests include allyesconfig/allmodconfig, COMPILE_TEST builds on non-TI architectures, and platform-specific configs for DaVinci, OMAP, DRA7, AM33xx, and K3.
