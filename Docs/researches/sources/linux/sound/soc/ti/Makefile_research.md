# Research: sources/linux/sound/soc/ti/Makefile

## Purpose
This Makefile maps Texas Instruments ASoC Kconfig symbols to platform DMA helper objects, CPU DAI driver modules, and machine driver modules.

## Important APIs/data structures
Object groups include `snd-soc-ti-edma-y := edma-pcm.o`, `snd-soc-davinci-asp-y := davinci-i2s.o`, `snd-soc-davinci-mcasp-y := davinci-mcasp.o`, and `snd-soc-ams-delta-y := ams-delta.o`. `obj-$(CONFIG_...)` lines connect Kconfig symbols to module objects.

## Control flow
Kbuild expands each enabled `CONFIG_SND_SOC_*` symbol into an object target. Composite module names collect their `-y` object lists, producing modules such as `snd-soc-ti-edma`, `snd-soc-davinci-asp`, `snd-soc-davinci-mcasp`, `snd-soc-davinci-evm`, and `snd-soc-ams-delta`.

## Dependencies
Dependencies are not declared here; they come from `Kconfig`. This file assumes symbols select the required source files and that referenced files exist in the same directory.

## Integration points
The file is the build integration point for the listed TI sources. It connects `edma-pcm.c`, `davinci-i2s.c`, `davinci-mcasp.c`, `davinci-evm.c`, and `ams-delta.c` to their Kconfig symbols. It also lists other TI drivers in the same subsystem, though this research item is limited to the listed files.

## Risks
Incorrect object grouping breaks module names and symbol resolution for machine drivers. A Kconfig symbol without a matching `obj-$()` entry will never build. Adding an object to a composite target can affect module autoload names and dependencies.

## Test/build signals
The primary signal is successful Kbuild inclusion under each relevant `CONFIG_SND_SOC_*` symbol. `make M=sound/soc/ti` or a kernel build with selected TI symbols should produce the expected `.o` or `.ko` files. Link errors would reveal missing helper exports between CPU DAI and DMA backend modules.
