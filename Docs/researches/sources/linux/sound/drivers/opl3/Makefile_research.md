# Research: sources/linux/sound/drivers/opl3/Makefile

## Purpose
This Makefile defines how the ALSA OPL3 FM support is split into a low-level library object and an optional sequencer synth object.

## Important APIs/data structures
- `snd-opl3-lib-y` combines `opl3_lib.o` and `opl3_synth.o`.
- `snd-opl3-synth-y` combines `opl3_seq.o`, `opl3_midi.o`, and `opl3_drums.o`.
- `opl3_oss.o` is added when `CONFIG_SND_SEQUENCER_OSS` is non-empty.
- `obj-$(CONFIG_SND_OPL3_LIB)`, `obj-$(CONFIG_SND_OPL4_LIB)`, and `obj-$(CONFIG_SND_OPL3_LIB_SEQ)` control inclusion.

## Control flow
Kbuild first composes the library and synth composite objects from the listed members, then links those composites depending on ALSA OPL3/OPL4 configuration. OPL4 also pulls in `snd-opl3-lib.o`, because the OPL4 device includes an OPL3-compatible FM block.

## Dependencies
The Makefile depends on Kbuild composite-object conventions and ALSA config symbols. It also encodes the optional dependency on OSS sequencer emulation.

## Integration points
The OPL3 library is shared by standalone OPL3 drivers and by OPL4 support. Sequencer-facing code is isolated behind `CONFIG_SND_OPL3_LIB_SEQ`, while OSS emulation is folded into the synth object only when configured.

## Risks
Because `CONFIG_SND_OPL4_LIB` also links `snd-opl3-lib.o`, changes to the library object affect OPL4 users even when OPL3 standalone support is not selected. Conditional inclusion of `opl3_oss.o` means unresolved references must remain guarded in headers and source.

## Test/build signals
Useful build signals are successful compilation for combinations of `CONFIG_SND_OPL3_LIB`, `CONFIG_SND_OPL4_LIB`, `CONFIG_SND_OPL3_LIB_SEQ`, and `CONFIG_SND_SEQUENCER_OSS`, especially allmodconfig-style builds where duplicate object inclusion would surface.
