# Research: sources/linux/include/sound/compress_driver.h

## Purpose
This header defines the kernel driver interface for ALSA compressed offload streams. It models compressed stream runtime state, DSP callback operations, compressed devices, optional accelerator tasks, buffer helpers, and notification APIs.

## Important APIs/Data Structures
`struct snd_compr_task_runtime` describes optional input/output DMA-buffer tasks when `CONFIG_SND_COMPRESS_ACCEL` is enabled. `struct snd_compr_runtime` stores stream state, ops, ring buffer, fragment layout, byte counters, wait queue, driver private data, DMA buffer mapping, and optional task list/counters. `struct snd_compr_stream` ties a runtime to a compressed device, direction, error work, stream flags, private data, and DMA buffer. `struct snd_compr_ops` is the DSP driver callback table for open/free, params, metadata, trigger, pointer, copy or mmap/ack, capability queries, and optional task operations. `struct snd_compr` represents the registered compressed device. APIs include `snd_compress_new()`, fragment/drain notifications, runtime buffer assignment, page allocation/free, stop-on-error, and optional task completion.

## Control Flow
A driver creates a compressed device with `snd_compress_new()` and supplies `snd_compr_ops`. Userspace opens a stream, sets parameters and metadata, triggers start/pause/resume/drain/stop, and polls pointer/capability state through framework code that calls the driver callbacks. Drivers notify progress with `snd_compr_fragment_elapsed()` and drain completion with `snd_compr_drain_notify()`. Buffer setup either allocates pages or attaches a runtime DMA buffer with `snd_compr_set_runtime_buffer()`.

## Dependencies
The header includes Linux types/scheduling, ALSA core, compress offload UAPI, ALSA base ABI, and PCM definitions. It uses wait queues, delayed work, DMA buffers, VMAs, and PCM state values.

## Integration Points
It integrates DSP/offload audio drivers with ALSA compressed-offload userspace APIs. PCM state values are reused for compressed stream state. DMA buffer helpers connect low-level memory allocation to framework accounting and poll wakeups.

## Risks
The callback table has mandatory and optional operations that are documented but not enforced by the type system. Drivers must not implement incompatible `copy` and mmap behavior. Drain handling mutates runtime state and flags; incorrect use can leave userspace stuck in draining or setup states. Optional accelerator task fields are present only under configuration guards.

## Test/Build Signals
Build signals include configurations with and without `CONFIG_SND_COMPRESS_ACCEL`. Runtime signals include successful open/set_params/trigger/pointer cycles, poll wakeups after fragment elapsed, correct drain and partial-drain state transitions, DMA buffer allocation/free without leaks, and capability queries matching DSP support.

