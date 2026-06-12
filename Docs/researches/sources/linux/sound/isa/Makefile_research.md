# Research: sources/linux/sound/isa/Makefile

## Purpose
This Makefile maps top-level ALSA ISA Kconfig symbols to module objects and descends into ISA driver subdirectories.

## Important APIs/Data Structures
Composite object definitions include `snd-adlib-y`, `snd-als100-y`, `snd-azt2320-y`, `snd-cmi8328-y`, `snd-cmi8330-y`, `snd-es18xx-y`, `snd-opl3sa2-y`, `snd-sc6000-y`, and `snd-sscape-y`. `obj-*` lines bind these to their matching `CONFIG_SND_*` symbols.

## Control Flow
Kbuild includes each top-level object when its driver symbol is enabled. When `CONFIG_SND` is enabled, it descends into ISA subdirectories such as `ad1816a/`, `ad1848/`, `cs423x/`, `es1688/`, `galaxy/`, `gus/`, `msnd/`, `opti9xx/`, `sb/`, `wavefront/`, and `wss/`.

## Dependencies
This file depends on the symbol definitions in `sound/isa/Kconfig` and the existence of corresponding source files/subdirectory Makefiles.

## Integration Points
It is the build bridge between ISA Kconfig selections and actual ALSA ISA driver modules. Subdirectory builds provide chip families with multiple source files or variants.

## Risks
Mismatch between Kconfig symbol names, object names, and source files causes missing modules or link failures. The unconditional subdirectory descent under `CONFIG_SND` relies on subdirectory Makefiles to filter by their own symbols.

## Test/Build Signals
Build signals include expected module objects for selected ISA drivers and successful recursive builds of ISA subdirectories under `CONFIG_SND`.
