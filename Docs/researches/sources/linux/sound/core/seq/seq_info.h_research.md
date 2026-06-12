# Research: sources/linux/sound/core/seq/seq_info.h

Purpose

This header declares sequencer proc info reader and lifecycle functions, with no-op stubs when procfs support is disabled.

Important APIs/Data Structures

- Reader declarations include `snd_seq_info_clients_read`, `snd_seq_info_timer_read`, and `snd_seq_info_queues_read`.
- Lifecycle declarations are `snd_seq_info_init` and `snd_seq_info_done` under `CONFIG_SND_PROC_FS`.
- Inline stubs return success or do nothing when procfs is disabled.

Control Flow

`seq.c` can call `snd_seq_info_init` and `snd_seq_info_done` unconditionally; preprocessor selection decides whether real proc registration or stubs are used.

Dependencies

The real declarations depend on ALSA proc info types such as `struct snd_info_entry` and `struct snd_info_buffer`, supplied by includers in this subsystem.

Integration Points

Implemented by `seq_info.c` and consumed by `seq.c`. Reader functions are implemented in client manager, queue, and timer code.

Risks

The stub behavior must match init expectations: returning zero prevents procfs-disabled builds from failing sequencer initialization. Missing prototypes can hide reader signature mismatches until procfs builds.

Test/Build Signals

Build with `CONFIG_SND_PROC_FS` both enabled and disabled. Runtime proc read tests apply only to enabled builds.
