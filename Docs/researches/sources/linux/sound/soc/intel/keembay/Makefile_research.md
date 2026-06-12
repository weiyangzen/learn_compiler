# Research: sources/linux/sound/soc/intel/keembay/Makefile

## Purpose

This Makefile wires the Intel KeemBay ASoC platform driver into Kbuild.

## Important APIs and Data Structures

- `snd-soc-kmb_platform-y` contains `kmb_platform.o`.
- `obj-$(CONFIG_SND_SOC_INTEL_KEEMBAY)` links `snd-soc-kmb_platform.o` when the KeemBay audio option is enabled.

## Control Flow

Kbuild evaluates the config symbol and either descends into compiling the platform object or omits it.

## Dependencies

The object selection depends on `CONFIG_SND_SOC_INTEL_KEEMBAY` and the source file `kmb_platform.c`.

## Integration Points

This is the build-system bridge between KeemBay Kconfig selection and the platform driver that registers I2S, HDMI-I2S, and TDM DAIs.

## Risks

Wrong object names or config symbols would produce missing driver support or unresolved build artifacts.

## Test and Build Signals

A configured build with `CONFIG_SND_SOC_INTEL_KEEMBAY=y` or `m` should compile `kmb_platform.o` and produce the `snd-soc-kmb_platform` built-in object or module.
