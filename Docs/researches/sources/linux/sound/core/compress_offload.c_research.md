# Research: sources/linux/sound/core/compress_offload.c

## Purpose
`compress_offload.c` implements the ALSA compressed offload character-device framework. It provides open/release, read/write, polling, ioctl state transitions, buffer allocation, timestamp/availability accounting, drain/gapless handling, fatal-error reporting, optional accelerator task management, procfs reporting, and device registration.

## Important APIs/Data Structures
- `struct snd_compr_file` stores per-open capability flags and a `snd_compr_stream`.
- `snd_compress_new()` creates a compressed device and registers it with ALSA device management.
- `snd_compr_malloc_pages()` and `snd_compr_free_pages()` manage runtime DMA buffers for drivers.
- `snd_compr_stop_error()` transitions a stream to an error state and queues stop work.
- Optional `CONFIG_SND_COMPRESS_ACCEL` task helpers manage DMA-BUF-backed accelerator tasks and export `snd_compr_task_finished()`.
- `snd_compr_file_ops` exposes open, release, read, write, ioctl, compat ioctl, mmap, and poll handlers.

## Control Flow
Open derives direction from file access mode, looks up the ALSA compressed minor, validates direction, allocates runtime state, initializes wait queues/task lists, and calls the driver's `open()`. `SET_PARAMS` validates codec/buffer parameters, allocates a buffer if needed, calls driver `set_params()`, and moves to SETUP. Playback writes copy data into the ring buffer or delegate to driver `copy()`, update total bytes, and move SETUP to PREPARED. Capture reads delegate to `copy()` and update transferred bytes.

Ioctls implement caps, codec caps, params, metadata, timestamps, availability, pause/resume/start/stop/drain/partial-drain/next-track, plus accelerator task create/start/stop/free/status. State transitions enforce the documented compressed-stream state machine. Drain drops the device lock while sleeping until the driver notifies completion. Release stops active streams, frees tasks, calls driver `free()`, and releases buffers.

## Dependencies
- ALSA compressed offload UAPI and driver callbacks.
- ALSA card/device registration, procfs info, DMA allocation, wait queues, delayed work, poll, compat ioctl, and user-copy helpers.
- DMA-BUF APIs when accelerator support is enabled.

## Integration Points
- Driver authors fill `struct snd_compr_ops` and call `snd_compress_new()`.
- Userspace accesses `/dev/snd/comprC*D*` through the compressed offload ioctls.
- `snd_compr_drain_notify()` is expected from drivers to wake drain waiters.

## Risks
- State-machine mistakes can allow invalid read/write/trigger ordering.
- Availability math depends on monotonically updated 64-bit byte counters and driver pointer callbacks.
- Drain waits intentionally unlock the device mutex, so driver notifications must synchronize correctly.
- Accelerator tasks rely on correct DMA-BUF ownership, fd installation, and active task accounting.

## Test/Build Signals
- Build with `CONFIG_SND_COMPRESS_OFFLOAD` and with/without `CONFIG_SND_COMPRESS_ACCEL` and `CONFIG_COMPAT`.
- Runtime tests should cover playback write/start/pause/resume/drain/stop, capture read/start/stop, timestamp and avail ioctls, fatal XRUN/error handling, and procfs info when verbose procfs is enabled.
- Accelerator builds should test task fd creation, start, finish notification, poll readiness, stop, and free.
