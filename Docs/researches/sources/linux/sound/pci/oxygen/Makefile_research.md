# Research: sources/linux/sound/pci/oxygen/Makefile

## Purpose
This Kbuild fragment defines the ALSA Oxygen driver modules built from this directory. It separates the common C-Media Oxygen helper library from specific PCI card drivers for generic Oxygen, Studio Evolution SE6X, and Asus Virtuoso/Xonar cards.

## Important APIs/Data Structures
The key build variables are `snd-oxygen-lib-y`, `snd-oxygen-y`, `snd-se6x-y`, and `snd-virtuoso-y`. They map object lists to module names, while `obj-$(CONFIG_SND_...)` gates each module on the selected kernel configuration symbol.

## Control Flow
There is no runtime control flow. Build flow is declarative: Kbuild first compiles the listed objects, links each `snd-*` module from its object list, then includes those modules only when the associated `CONFIG_SND_OXYGEN_LIB`, `CONFIG_SND_OXYGEN`, `CONFIG_SND_SE6X`, or `CONFIG_SND_VIRTUOSO` symbol is enabled.

## Dependencies
The generic and board-specific modules depend on `snd-oxygen-lib.o` for exported helper functions in `oxygen_io.c`, `oxygen_lib.c`, `oxygen_mixer.c`, and `oxygen_pcm.c`. The Virtuoso module includes multiple Xonar model files, including `xonar_wm87x6.o`, which is outside this work item but referenced by `virtuoso.c` through `get_xonar_wm87x6_model()`.

## Integration Points
This file integrates with upper-level ALSA PCI Kconfig selection and the kernel module loader. It also encodes the ownership split used by the source: `oxygen.o` covers generic C-Media and Xonar DG/DGX, `se6x.o` covers SE6X, and `virtuoso.o` dispatches to Xonar model helpers.

## Risks
Changing object membership can silently remove model support or create unresolved symbols, especially because `virtuoso.o` relies on several model-provider translation units. The library must be enabled whenever any dependent driver is built.

## Test/Build Signals
Successful signals are module link completion for `snd-oxygen-lib`, `snd-oxygen`, `snd-se6x`, and `snd-virtuoso`, and absence of unresolved symbols for exported Oxygen helper APIs and Xonar model dispatch functions.
