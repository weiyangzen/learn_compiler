# Research: sources/linux/sound/oss/dmasound/dmasound.h

## Purpose
This header defines the shared interface between the legacy OSS dmasound core and machine-specific backends. It provides OSS minor constants, format conversion helpers, runtime configuration structures, machine operation hooks, queue state, ioctl helpers, and global externs used by Atari/Amiga/Q40-style DMA sound drivers.

## Important APIs and Data Structures
Important constants include OSS minor IDs such as `SND_DEV_DSP`, `SND_DEV_AUDIO`, and `SND_DEV_STATUS`; buffer limits such as `MIN_BUFFERS`, `MAX_BUFSIZE`, and `DEFAULT_BUFF_SIZE`; endian conversion helpers `le2be16()` and `le2be16dbl()`; and ioctl wrappers `IOCTL_IN()` and `IOCTL_OUT()`.

Key structures are `SETTINGS`, `MACHINE`, `TRANS`, `struct sound_settings`, and `struct sound_queue`. `MACHINE` is the backend vtable with DMA allocation/free, IRQ init/cleanup, hardware init/silence, format/volume/tone/gain setters, playback/record hooks, mixer hooks, queue setup/open hooks, state reporting, and hardware capability fields. `TRANS` contains per-format user-to-DMA conversion functions. `struct sound_settings` stores active machine and format/mixer state. `struct sound_queue` tracks dmasound write queue buffers, fragment sizing, front/rear/count state, active DMA frames, waitqueues, and underrun/error state.

## Control Flow
The header has no standalone execution. It defines inline wrappers `dmasound_set_volume()`, `dmasound_set_bass()`, `dmasound_set_treble()`, and `dmasound_set_gain()` that dispatch through the active `dmasound.mach` callbacks. Queue macros and externs let the shared core and backend coordinate playback wakeups and buffer state.

## Dependencies
The file depends on Linux types, user-copy helpers through ioctl macros, waitqueue and spinlock types through included users, and configuration symbols determining whether 8-bit conversion tables are available. It declares externs supplied by the dmasound core, including `dmasound_init()`, `dmasound_deinit()`, `dmasound`, `dmasound_write_sq`, conversion tables, and `dmasound_catchRadius`.

## Integration Points
Machine backends such as `dmasound_atari.c` fill a `MACHINE` instance, assign it to global `dmasound.mach`, and then call `dmasound_init()`. The shared core uses the hooks, settings, queue definitions, and conversion table pointers to implement OSS devices and playback buffering.

## Risks
This is a shared ABI-like header inside a legacy subsystem: structure layout or semantic changes affect all machine backends and the core. Many hooks are optional, so callers must check for `NULL` where appropriate. The global `dmasound` and `write_sq` state encourages tight coupling and requires correct locking by consumers. Buffer constants vary by config, which can change backend expectations.

## Test and Build Signals
Build success is demonstrated by all dmasound backends and `dmasound_core.o` compiling against the same hook structures. Runtime signals include successful machine assignment, OSS ioctl behavior through `IOCTL_IN/OUT`, working queue wakeups, and format conversion paths selected through `TRANS`. Bad signals include structure initializer mismatches, missing extern definitions, or NULL callback dereferences.
