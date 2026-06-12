# Research: sources/linux/sound/pci/aw2/Makefile

## Purpose
The `aw2/Makefile` defines how the Emagic Audiowerk2 ALSA PCI driver is built inside the kernel sound PCI tree.

## Important APIs/Data Structures
The makefile declares `snd-aw2-objs := aw2-alsa.o aw2-saa7146.o` and adds `snd-aw2.o` to `obj-$(CONFIG_SND_AW2)`. There are no C APIs or data structures in this file.

## Control Flow
Build control is straightforward: when `CONFIG_SND_AW2` is enabled, Kbuild links `aw2-alsa.o` and `aw2-saa7146.o` into the `snd-aw2` module or built-in object. `aw2-tsl.c` is not listed because it is included directly by `aw2-saa7146.c`.

## Dependencies
The makefile depends on the kernel Kbuild system and the `CONFIG_SND_AW2` configuration symbol. It assumes `aw2-alsa.c` and `aw2-saa7146.c` are the only separately compiled C sources for the driver.

## Integration Points
The resulting `snd-aw2` object contains ALSA PCI/card/PCM/control logic from `aw2-alsa.c` and SAA7146 hardware programming from `aw2-saa7146.c`. It is registered as a PCI driver by the module code in `aw2-alsa.c`.

## Risks
Adding `aw2-tsl.o` here would duplicate definitions because `aw2-saa7146.c` includes `aw2-tsl.c`. Omitting either listed object would break linkage for ALSA callbacks or SAA7146 helper functions. Configuration gating means build tests must enable `CONFIG_SND_AW2`.

## Test/Build Signals
Build validation is `snd-aw2.o` appearing when `CONFIG_SND_AW2=y` or `m`, with symbols from both listed objects resolved. A negative build signal would be duplicate TSL table symbols or unresolved `snd_aw2_saa7146_*` functions.
