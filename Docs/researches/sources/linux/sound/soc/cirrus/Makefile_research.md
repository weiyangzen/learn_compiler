# Research: sources/linux/sound/soc/cirrus/Makefile

## Purpose
This Makefile maps Cirrus Logic EP93xx ASoC Kconfig symbols to kernel objects. It builds the EP93xx PCM platform support and EP93xx I2S controller module objects.

## Important APIs and Data Structures
The composite object `snd-soc-ep93xx-y` contains `ep93xx-pcm.o`. The composite object `snd-soc-ep93xx-i2s-y` contains `ep93xx-i2s.o`. `obj-$(CONFIG_SND_EP93XX_SOC)` and `obj-$(CONFIG_SND_EP93XX_SOC_I2S)` attach those composite objects to the kernel build based on Kconfig.

## Control Flow
Kbuild first evaluates the `*-y` object lists, then includes the composite objects when the matching config symbol is enabled. If a symbol is `m`, the corresponding composite is built as a module; if `y`, it is linked built-in.

## Dependencies
The file depends on the symbols defined in `sources/linux/sound/soc/cirrus/Kconfig`. It also assumes the listed implementation files exist in the same directory and that the upper-level sound/soc build includes this directory when Cirrus support is selected.

## Integration Points
`snd-soc-ep93xx.o` provides `devm_ep93xx_pcm_platform_register()` from `ep93xx-pcm.c`. `snd-soc-ep93xx-i2s.o` provides the `ep93xx-i2s` platform driver and calls the PCM registration helper. The split lets a base PCM support object be selected by the platform while I2S support remains separately gated.

## Risks
If `SND_EP93XX_SOC_I2S` is enabled without the base support, Kconfig should prevent it; this Makefile itself does not enforce that dependency. Any rename of the C files or config symbols must update both this file and Kconfig together.

## Test and Build Signals
Expected build output includes `ep93xx-pcm.o` when `CONFIG_SND_EP93XX_SOC` is set and `ep93xx-i2s.o` when `CONFIG_SND_EP93XX_SOC_I2S` is set. Link success confirms that the I2S object resolves `devm_ep93xx_pcm_platform_register()` from the PCM composite.
