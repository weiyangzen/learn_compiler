# Research: sources/linux/sound/isa/sb/Makefile

## Purpose
This Makefile defines ALSA Sound Blaster-family ISA module composition. It lists common SB, SB8, SB16, CSP, SBAWE, EMU8000 synth, and Jazz16 object groupings and connects them to Kconfig symbols.

## Important APIs/Data Structures
Important build variables include `snd-sb-common-y`, `snd-sb8-dsp-y`, `snd-sb16-dsp-y`, `snd-sb16-csp-y`, `snd-sbawe-y`, `snd-emu8000-synth-y`, and `snd-jazz16-y`. The `obj-$(CONFIG_...)` lines select module objects, and an `ifeq ($(CONFIG_SND_SB16_CSP),y)` block links CSP support into SB16 and SBAWE when built-in.

## Control Flow
Kbuild evaluates the `CONFIG_SND_*` symbols, then includes the corresponding object groups. `CONFIG_SND_SBAWE_SEQ` builds the EMU8000 sequencer synth module from `emu8000_synth.o`, `emu8000_callback.o`, `emu8000_patch.o`, and `emu8000_pcm.o`.

## Dependencies
The Makefile depends on Kbuild and Sound Blaster Kconfig symbols outside this file. It assumes the source files listed in each object group are present and that shared symbols between SBAWE and EMU8000 synth are available through normal module linkage/export.

## Integration Points
The file is the build integration point for the EMU8000 files in this work item and for `jazz16.c`. It also links `emu8000.o` into `snd-sbawe`, while the sequencer-facing EMU8000 synth support is built separately as `snd-emu8000-synth`.

## Risks
Conditional CSP inclusion can affect both SB16 and SBAWE object composition. EMU8000 support is split between `snd-sbawe` and `snd-emu8000-synth`, so exported symbols and configuration ordering must stay consistent.

## Test/Build Signals
Build signals include successful generation of selected SB-family module objects, especially `snd-sbawe.o`, `snd-emu8000-synth.o`, and `snd-jazz16.o` for the files covered here.
