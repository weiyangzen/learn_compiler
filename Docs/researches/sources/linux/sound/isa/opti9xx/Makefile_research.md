# Research: sources/linux/sound/isa/opti9xx/Makefile

## Purpose
This Makefile defines ALSA module objects for OPTi9xx-family ISA drivers. It maps Kconfig symbols to build targets for OPTi92x AD1848, OPTi92x CS4231, OPTi93x, and miroSOUND variants.

## Important APIs/Data Structures
The relevant build variables are `snd-opti92x-ad1848-y`, `snd-opti92x-cs4231-y`, `snd-opti93x-y`, and `snd-miro-y`, each assigning one source object. The `obj-$(CONFIG_...)` lines connect those module objects to configuration symbols.

## Control Flow
Kbuild evaluates the selected `CONFIG_SND_*` symbols. If a symbol is enabled, the corresponding module object is included in the build. The wrapper sources `opti92x-cs4231.c` and `opti93x.c` compile the shared `opti92x-ad1848.c` body with different preprocessor symbols.

## Dependencies
The Makefile depends on Linux Kbuild conventions and Kconfig symbols declared outside this file. It assumes the listed `.c` files exist in the same directory.

## Integration Points
The generated objects become ALSA ISA sound modules under the broader `sound/isa` build. `snd-miro` is built independently, while the three OPTi92x/93x variants share implementation through source inclusion.

## Risks
Because `opti92x-cs4231.c` and `opti93x.c` are wrappers, build flags and source inclusion must remain consistent with the shared implementation. Missing Kconfig symbols or renamed source files would silently drop modules from selected builds.

## Test/Build Signals
The direct build signal is Kbuild producing `snd-opti92x-ad1848.o`, `snd-opti92x-cs4231.o`, `snd-opti93x.o`, or `snd-miro.o` when the corresponding config symbols are enabled.
