# Research: sources/linux/sound/ppc/Makefile

## Purpose
This Makefile defines the ALSA PowerPC sound driver objects for the legacy PowerMac and PS3 drivers.

## Important APIs/Data Structures
- `snd-powermac-y` combines `powermac.o`, `pmac.o`, `awacs.o`, `burgundy.o`, `daca.o`, `tumbler.o`, `keywest.o`, and `beep.o` into one module.
- `obj-$(CONFIG_SND_POWERMAC)` links the composite `snd-powermac` target.
- `obj-$(CONFIG_SND_PS3)` links `snd_ps3.o`.

## Control Flow
The kernel build system includes the objects according to Kconfig settings. For PowerMac, codec and support files are always linked into the composite object, while runtime detection chooses the active codec model.

## Dependencies
This file depends on Kconfig symbols from `Kconfig` and the listed source files existing. It also references `tumbler.o`, which is outside this work item but part of the composite PowerMac module.

## Integration Points
`powermac.c` is the module entry point for the composite PowerMac target, with `pmac.c` and codec files providing internals. `snd_ps3.c` is independent and builds as its own module/object.

## Risks
Removing a support object from `snd-powermac-y` can break model-specific symbols used by `powermac.c` or `pmac.h`. Adding new codec support requires updating this list or it will not be linked.

## Test/Build Signals
Build signals are successful compilation and linking of `snd-powermac.o` under `CONFIG_SND_POWERMAC` and `snd_ps3.o` under `CONFIG_SND_PS3`, with no unresolved codec, keywest, or beep symbols.
