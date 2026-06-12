# Research: sources/linux/sound/core/seq/Makefile

Purpose

This Makefile assembles the ALSA sequencer core and optional sequencer client modules based on Kconfig symbols. It defines which source objects form `snd-seq.o` and which optional modules are emitted.

Important APIs/Data Structures

- `snd-seq-y` lists the core sequencer object set: `seq.o`, `seq_lock.o`, `seq_clientmgr.o`, `seq_memory.o`, `seq_queue.o`, `seq_fifo.o`, `seq_prioq.o`, `seq_timer.o`, `seq_system.o`, and `seq_ports.o`.
- Conditional additions include `seq_info.o` for procfs and `seq_ump_convert.o` for UMP conversion.
- Separate module object lists define MIDI, MIDI emulation, MIDI event, dummy, virmidi, and UMP client modules.
- `obj-$(CONFIG_...)` lines connect Kconfig to object/module compilation.

Control Flow

Kbuild evaluates configuration symbols, appends conditional objects to module lists, descends into `oss/` when `CONFIG_SND_SEQUENCER_OSS` is enabled, and builds optional modules for selected client features.

Dependencies

It consumes symbols from `sources/linux/sound/core/seq/Kconfig` and relies on source files in the same directory plus the `oss/` subdirectory. It also assumes the broader ALSA Kbuild context provides module naming and linking for `snd-*` objects.

Integration Points

This file is the build integration point for `seq.c`, `seq_clientmgr.c`, `seq_fifo.c`, `seq_lock.c`, `seq_info.c`, and other sequencer files outside this work item. It also links `oss/Makefile` for OSS emulation.

Risks

Removing a core object from `snd-seq-y` can cause link failures or missing runtime functionality. Conditional objects must line up with preprocessor guards in the code; for example, proc info registration expects `seq_info.o` only when procfs support is configured.

Test/Build Signals

Build `CONFIG_SND_SEQUENCER=y` and `m`, with `CONFIG_SND_PROC_FS` and `CONFIG_SND_SEQ_UMP` toggled. Also build optional modules to confirm object names match generated module targets.
