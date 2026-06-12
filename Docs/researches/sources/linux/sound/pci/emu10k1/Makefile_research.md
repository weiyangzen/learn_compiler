# Research: sources/linux/sound/pci/emu10k1/Makefile

## Purpose
This Makefile defines how ALSA EMU10K1-family PCI sound drivers are built. It groups the core EMU10K1 module, optional proc support, the wavetable synth module, and the separate EMU10K1X module under kernel configuration symbols.

## Important APIs/Data Structures
The key build variables are `snd-emu10k1-y`, `snd-emu10k1-$(CONFIG_SND_PROC_FS)`, `snd-emu10k1-synth-y`, `snd-emu10k1x-y`, and the `obj-$(CONFIG_*)` module selectors. The core module includes `emu10k1.o`, `emu10k1_main.o`, IRQ, memory, voice, MPU-401, PCM, I/O, mixer, FX, timer, and P16V objects. The synth module is composed of `emu10k1_synth.o`, `emu10k1_callback.o`, and `emu10k1_patch.o`.

## Control Flow
Kbuild evaluates configuration flags and expands the relevant object lists. `CONFIG_SND_EMU10K1` builds the main `snd-emu10k1` module, `CONFIG_SND_EMU10K1_SEQ` builds the sequencer synth module, and `CONFIG_SND_EMU10K1X` builds the distinct `snd-emu10k1x` module.

## Dependencies
The file depends on Linux kernel Kbuild conventions and ALSA configuration symbols. The source files listed here depend on many headers and objects outside this work item, but this report only describes the listed Makefile content.

## Integration Points
This Makefile is the build integration point between EMU10K1 source files and the kernel module system. It also shows that the synth files in this work item are not linked into the main module; they form `snd-emu10k1-synth`.

## Risks
Object list changes can silently drop hardware features, synth support, proc diagnostics, or P16V support. Configuration-gated objects such as `emuproc.o` must not be referenced unconditionally elsewhere.

## Test/Build Signals
Build signals are successful Kbuild module builds under `CONFIG_SND_EMU10K1`, `CONFIG_SND_EMU10K1_SEQ`, `CONFIG_SND_PROC_FS`, and `CONFIG_SND_EMU10K1X` combinations. Link errors would expose missing or misplaced objects.
