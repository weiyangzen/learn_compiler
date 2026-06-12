# Research: sources/linux/sound/soc/apple/Kconfig

## Purpose
This Kconfig fragment exposes Apple Silicon MCA ASoC support to kernel configuration under an `Apple` menu.

## Important APIs and Data Structures
The only config symbol is `SND_SOC_APPLE_MCA`, a tristate option named "Apple Silicon MCA driver". It depends on `ARCH_APPLE || COMPILE_TEST` and selects `SND_DMAENGINE_PCM`.

## Control Flow
There is no runtime flow. Configuration flow is declarative: when the symbol is enabled, Kbuild can compile the MCA driver, and the selected DMAEngine PCM helper becomes available.

## Dependencies
The driver is intended for Apple architecture builds but can be compile-tested elsewhere. Its selected dependency reflects that `mca.c` uses ALSA DMAEngine PCM helper APIs directly.

## Integration Points
This symbol is consumed by `sound/soc/apple/Makefile`, which builds `snd-soc-apple-mca.o` from `mca.o`. It also controls whether OF-compatible Apple MCA platform devices can bind to the module.

## Risks
The dependency does not explicitly select all runtime infrastructure used by `mca.c` such as OF, clock, reset, PM domain, regmap, and DMA OF helpers; those are normally present on the target architecture or supplied by broader kernel options. Compile-test builds are useful for catching missing includes or conditional assumptions.

## Test and Build Signals
Build signals are that `SND_SOC_APPLE_MCA=m/y` compiles the MCA module and pulls in DMAEngine PCM support. Runtime signals require a matching `apple,t8103-mca` or `apple,mca` device tree node and working clocks, resets, power domains, and DMA channels.
