# Research: sources/linux/sound/drivers/opl4/Makefile

## Purpose
This Makefile builds the ALSA OPL4 low-level library and optional wavetable sequencer synth support.

## Important APIs/data structures
- `snd-opl4-lib-y` contains `opl4_lib.o` and `opl4_mixer.o`.
- `snd-opl4-lib-$(CONFIG_SND_PROC_FS)` conditionally adds `opl4_proc.o`.
- `snd-opl4-synth-y` contains `opl4_seq.o`, `opl4_synth.o`, and `yrw801.o`.
- `obj-$(CONFIG_SND_OPL4_LIB)` and `obj-$(CONFIG_SND_OPL4_LIB_SEQ)` select the composite modules.

## Control flow
Kbuild composes the OPL4 library object for hardware access and mixer controls, optionally includes proc memory access, and separately composes the sequencer/wavetable synth object when OPL4 sequencer support is enabled.

## Dependencies
The file depends on ALSA OPL4 config symbols and Kbuild composite-object conventions. `CONFIG_SND_PROC_FS` controls whether runtime memory inspection support is compiled.

## Integration points
The OPL4 library is linked for card drivers that call `snd_opl4_create()`. The synth object binds to the seq device created by `opl4_lib.c` and supplies the wavetable MIDI port.

## Risks
Proc support is compiled into the library only when configured, so `opl4_local.h` must keep inline fallbacks synchronized. Synth support depends on the library exporting the seq device only for hardware variants that support it.

## Test/build signals
Build with and without `CONFIG_SND_PROC_FS`, and with `CONFIG_SND_OPL4_LIB_SEQ` enabled/disabled. Successful links show that conditional proc and seq symbols are correctly guarded.
