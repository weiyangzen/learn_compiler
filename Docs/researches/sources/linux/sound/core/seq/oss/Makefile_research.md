# Research: sources/linux/sound/core/seq/oss/Makefile

Purpose

This Makefile defines the OSS sequencer emulation module composition. It builds `snd-seq-oss.o` from the OSS compatibility layer sources when `CONFIG_SND_SEQUENCER_OSS` is enabled.

Important APIs/Data Structures

- `snd-seq-oss-y` includes registration, init/reset, timer, ioctl, event conversion, read/write, synth, MIDI, read queue, and write queue objects.
- `obj-$(CONFIG_SND_SEQUENCER_OSS) += snd-seq-oss.o` binds the module to the Kconfig option.

Control Flow

Kbuild compiles each listed `seq_oss*.o` object, links them into `snd-seq-oss.o`, and includes the module only for the OSS sequencer configuration.

Dependencies

The listed objects depend on the main sequencer core module and the OSS emulation Kconfig dependencies. `seq_oss.c` supplies module init/exit and file operations, while the remaining objects supply the internal implementation.

Integration Points

This is the build-side integration point for `/dev/sequencer` and `/dev/music` emulation. It ensures all local implementation pieces are linked into the same module so cross-file symbols such as `snd_seq_oss_open`, `snd_seq_oss_process_event`, and queue helpers resolve.

Risks

Omitting an object can break link-time symbol resolution or silently remove a behavior path such as timer commands or MIDI mapping. Adding dependencies here without Kconfig updates can create builds that fail only for specific configurations.

Test/Build Signals

Build with `CONFIG_SND_SEQUENCER_OSS=m` and `y`. The resulting artifact should be `snd-seq-oss`, and module load should register OSS sequencer and music minor devices.
