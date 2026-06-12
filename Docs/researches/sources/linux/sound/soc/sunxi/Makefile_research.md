# Research: sources/linux/sound/soc/sunxi/Makefile

## Purpose

This Makefile maps Sunxi ALSA SoC Kconfig symbols to the object files that implement each driver. It is the build-system bridge between the options declared in `Kconfig` and the C sources in this directory.

## Important APIs/data structures

- `obj-$(CONFIG_SND_SUN4I_CODEC) += sun4i-codec.o`
- `obj-$(CONFIG_SND_SUN4I_I2S) += sun4i-i2s.o`
- `obj-$(CONFIG_SND_SUN4I_SPDIF) += sun4i-spdif.o`
- `obj-$(CONFIG_SND_SUN8I_CODEC_ANALOG) += sun8i-codec-analog.o`
- `obj-$(CONFIG_SND_SUN50I_CODEC_ANALOG) += sun50i-codec-analog.o`
- `obj-$(CONFIG_SND_SUN8I_CODEC) += sun8i-codec.o`
- `obj-$(CONFIG_SND_SUN8I_ADDA_PR_REGMAP) += sun8i-adda-pr-regmap.o`
- `obj-$(CONFIG_SND_SUN50I_DMIC) += sun50i-dmic.o`

## Control flow

There is no runtime control flow. During kbuild evaluation, each `obj-$(CONFIG_...)` expands to an object list when the symbol is built in (`y`) or modular (`m`), causing the corresponding driver source to compile and link into the kernel or module set.

## Dependencies

The Makefile depends on the Kconfig symbols declared in the Sunxi Kconfig file and on the source files named by each object rule. It is consumed by the parent Linux kernel build system.

## Integration points

The file integrates the requested Sunxi drivers with the broader ALSA SoC build: `sun4i-codec.c`, `sun4i-i2s.c`, `sun4i-spdif.c`, and `sun50i-codec-analog.c` are all reached through these object rules. It also references related Sunxi sources outside this work item, such as `sun8i-codec.c`, `sun8i-codec-analog.c`, `sun8i-adda-pr-regmap.c`, and `sun50i-dmic.c`.

## Risks

- A mismatch between Kconfig symbol names and Makefile rules would make an option ineffective.
- Adding a driver in Kconfig without adding an object here, or vice versa, creates confusing configuration/build behavior.
- Helper objects such as `sun8i-adda-pr-regmap.o` must remain available when analog codec options select their helper symbol.

## Test/build signals

The primary signal is kbuild output: enabling a symbol should compile the corresponding object exactly once, either built-in or as a module. `make M=sound/soc/sunxi` or full kernel builds with selected Sunxi audio symbols should validate the mapping.
