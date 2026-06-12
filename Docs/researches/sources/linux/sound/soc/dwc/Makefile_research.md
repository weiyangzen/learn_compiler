# Research: sources/linux/sound/soc/dwc/Makefile

## Purpose
This Makefile maps DesignWare ASoC Kconfig selections to object files.

## Important APIs and Data Structures
`obj-$(CONFIG_SND_DESIGNWARE_I2S) += designware_i2s.o` creates the module/built-in target for the driver. `designware_i2s-y := dwc-i2s.o` always includes the core DAI/platform driver. `designware_i2s-$(CONFIG_SND_DESIGNWARE_PCM) += dwc-pcm.o` conditionally adds the PIO PCM implementation.

## Control Flow
Kbuild evaluates the `CONFIG_` symbols and constructs `designware_i2s.o` from the listed constituent objects. When the core option is disabled, none of these objects are built. When the PIO option is enabled, `dwc-pcm.o` is linked with `dwc-i2s.o`.

## Dependencies
The file depends on `sources/linux/sound/soc/dwc/Kconfig` symbols and on the implementation files `dwc-i2s.c` and `dwc-pcm.c`.

## Integration Points
This is the build bridge between the Kconfig options and the driver code. It also ensures the PIO helper symbols referenced by `dwc-i2s.c` are present only when `local.h` declares real implementations rather than stubs.

## Risks
If `CONFIG_SND_DESIGNWARE_PCM` changes linkage semantics, unresolved references or unused stubs could appear. Because the PIO object is folded into the same `designware_i2s.o` target, it does not create a standalone module.

## Test and Build Signals
Expected build outputs are `dwc-i2s.o` for core builds and `dwc-pcm.o` additionally for PIO builds. A useful build matrix checks core as built-in/module and PIO enabled/disabled.
