# Research: sources/linux/sound/hda/core/ext/Makefile

## Purpose
This Makefile builds the HD-audio extended core module from its bus, controller, and stream helper objects when `CONFIG_SND_HDA_EXT_CORE` is enabled.

## Important APIs/Data Structures
- `snd-hda-ext-core-y := bus.o controller.o stream.o` defines the extended core object list.
- `obj-$(CONFIG_SND_HDA_EXT_CORE) += snd-hda-ext-core.o` links the aggregate object as built-in or module based on Kconfig.

## Control Flow
There is only build-time control flow. Kbuild includes the extended core module when the symbol is enabled and compiles the three implementation files into one aggregate.

## Dependencies
The Makefile depends on `SND_HDA_EXT_CORE` from `core/Kconfig`, which selects the base `SND_HDA_CORE`. The source files depend on exported base HDA core APIs for bus, command DMA, stream, and device support.

## Integration Points
The parent `core/Makefile` descends into this directory through `obj-$(CONFIG_SND_HDA_EXT_CORE) += ext/`. ASoC or DSP-oriented HDA users consume the exported symbols from this aggregate module.

## Risks
Omitting one of the three objects breaks a distinct extended-core surface: bus/driver registration, multilink/power control, or host/link stream management. The aggregate name is part of module dependency resolution for external users.

## Test/Build Signals
Successful build of `snd-hda-ext-core.o` verifies all extended symbols link against base HDA core. Module dependency checks should show the extended core depending on base HDA support.
