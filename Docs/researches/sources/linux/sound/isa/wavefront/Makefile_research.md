# Research: sources/linux/sound/isa/wavefront/Makefile

## Purpose
This Makefile defines how the ALSA WaveFront driver module is built. It groups the card-level, FX, synth, and MIDI implementation objects into one `snd-wavefront` module.

## Important APIs/data structures
- `snd-wavefront-y` lists the linked objects: `wavefront.o`, `wavefront_fx.o`, `wavefront_synth.o`, and `wavefront_midi.o`.
- `obj-$(CONFIG_SND_WAVEFRONT)` controls whether `snd-wavefront.o` is built.

## Control flow
There is no runtime control flow. At build time, Kbuild compiles and links the listed objects into a single module when `CONFIG_SND_WAVEFRONT` is enabled.

## Dependencies
The Makefile depends on the kernel Kbuild system and the availability of the four listed source files in this directory. The referenced `wavefront_synth.o` is part of the same module even though it is outside this work item.

## Integration points
The built module receives module init/exit from `wavefront.c`, FX hwdep routines from `wavefront_fx.c`, MIDI rawmidi ops from `wavefront_midi.c`, and synthesizer routines from `wavefront_synth.c`.

## Risks
Changing the object list can silently remove runtime functionality from the single module. Because card setup in `wavefront.c` calls symbols from the other objects, missing objects would cause link failures or feature loss.

## Test/build signals
The primary signal is successful Kbuild linkage of `snd-wavefront.o` under `CONFIG_SND_WAVEFRONT`. Runtime availability of PCM, synth hwdep, FX hwdep, and rawmidi devices indirectly confirms that the object list is complete.
