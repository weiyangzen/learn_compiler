# Research: sources/linux/sound/pci/pcxhr/Makefile

## Purpose

This Makefile defines how the Digigram PCXHR ALSA PCI driver is built by Kbuild. It groups the driver implementation files into the composite `snd-pcxhr` module and wires that module to the `CONFIG_SND_PCXHR` kernel configuration symbol.

## Important APIs/Data Structures

- `snd-pcxhr-y` is the Kbuild composite-object variable listing `pcxhr.o`, `pcxhr_hwdep.o`, `pcxhr_mixer.o`, `pcxhr_core.o`, and `pcxhr_mix22.o`.
- `obj-$(CONFIG_SND_PCXHR) += snd-pcxhr.o` makes the module conditional on the PCXHR driver config option.

## Control Flow

There is no runtime control flow. At build time, Kbuild compiles each listed source object, links them into `snd-pcxhr.o`, and includes that object only when `CONFIG_SND_PCXHR` is enabled as built-in or module.

## Dependencies

The object list encodes the source-level dependency split: `pcxhr.c` provides PCI/ALSA lifecycle, `pcxhr_core.c` provides DSP and interrupt transport, `pcxhr_hwdep.c` performs firmware loading and board setup, `pcxhr_mixer.c` creates controls, and `pcxhr_mix22.c` handles HR222/MIX22 stereo-board special cases.

## Integration Points

The file integrates the PCXHR directory with the parent ALSA PCI Kbuild hierarchy. The composite module name must match the module metadata and PCI driver registration in `pcxhr.c` through `KBUILD_MODNAME`.

## Risks

Leaving a source file out of `snd-pcxhr-y` would cause unresolved symbols for cross-file callbacks such as firmware setup, mixer creation, core RMH transport, or HR222 helpers. Adding files without matching config dependencies could also break minimal builds.

## Test/Build Signals

A successful `CONFIG_SND_PCXHR=m` build should produce `snd-pcxhr.ko` from the five listed objects. Link-time unresolved-symbol errors are the main signal that this object composition is incomplete or out of sync with the C files.
