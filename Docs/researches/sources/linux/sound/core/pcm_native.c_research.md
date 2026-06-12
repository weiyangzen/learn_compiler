# Research: sources/linux/sound/core/pcm_native.c

## Purpose

`pcm_native.c` implements the native ALSA PCM character-device interface and core PCM state machine. It owns open/release, ioctl dispatch, hardware/software parameter negotiation, linked-stream actions, start/stop/pause/suspend/resume/reset/prepare/drain/drop transitions, read/write and vector I/O entry points, mmap handling for status/control/data pages, poll/fasync support, kernel-internal ioctl support, and old/compat API adaptation.

## Important APIs/Data Structures

- `snd_pcm_f_ops[2]` registers playback and capture file operations.
- Stream locking helpers include `snd_pcm_stream_lock()`, `snd_pcm_stream_unlock()`, `snd_pcm_stream_lock_irq()`, `_snd_pcm_stream_lock_irqsave()`, nested variants, and `snd_pcm_stream_unlock_irqrestore()`. They choose spinlocks or mutexes based on `pcm->nonatomic`.
- `struct action_ops` abstracts multi-stream state transitions through `pre_action`, `do_action`, optional `undo_action`, and `post_action`.
- Parameter functions include `snd_pcm_hw_refine()`, `snd_pcm_hw_params()`, `snd_pcm_sw_params()`, `snd_pcm_hw_constraints_init()`, and `snd_pcm_hw_constraints_complete()`.
- State functions include `snd_pcm_set_state()`, `snd_pcm_get_state()`, `snd_pcm_start()`, `snd_pcm_stop()`, `snd_pcm_stop_xrun()`, `snd_pcm_suspend_all()`, `snd_pcm_kernel_ioctl()`, and internal pause/resume/reset/prepare/drain/drop helpers.
- User ABI helpers include `snd_pcm_common_ioctl()`, `snd_pcm_sync_ptr()`, `snd_pcm_ioctl_sync_ptr_compat()`, status32/status64 conversion, old hw-params conversion, and read/write ioctl wrappers.
- Mmap helpers include `snd_pcm_mmap_status()`, `snd_pcm_mmap_control()`, `snd_pcm_mmap_data()`, `snd_pcm_lib_default_mmap()`, and optional `snd_pcm_lib_mmap_iomem()`.
- `snd_pcm_known_rates` defines the fixed rate list used by parameter rules and `pcm_misc.c`.

## Control Flow

Open starts in playback or capture file operations, looks up the PCM minor, registers the card file, takes a module reference, waits on `pcm->open_wait` when no substream is available, attaches a runtime, initializes constraints, calls driver `open`, completes constraints from `runtime->hw`, and stores a `struct snd_pcm_file` in `file->private_data`.

Hardware parameter negotiation begins with user or kernel `HW_REFINE/HW_PARAMS`. `snd_pcm_hw_refine()` narrows requested masks and intervals by static constraints and dependency rules until stable. `snd_pcm_hw_params()` locks out buffer access, validates state and mmap count, refines and chooses a concrete configuration, allocates a managed DMA buffer if requested, calls driver `hw_params`, populates runtime format/rate/buffer fields, computes alignment and boundary, clears DMA memory to avoid information leaks, updates timer resolution and CPU latency QoS, and moves to `SETUP`.

State transitions use `snd_pcm_action()` for linked streams and `snd_pcm_action_nonatomic()` for operations that must hold buffer mutexes rather than IRQ locks. Start validates prepared playback data, triggers the driver, latches timestamps, initializes hardware pointer timing, fills silence if configured, and notifies timers. Stop unconditionally moves streams to the requested state and wakes waiters. Pause, suspend, resume, reset, prepare, drain, and drop are separate `action_ops` families with state-specific validation and rollback where needed.

Data paths validate runtime state and frame alignment, convert bytes to frames or samples, and call the transfer helpers from `pcm_lib.c`. Ioctls funnel through `snd_pcm_common_ioctl()`, which gates disconnected state and power management before dispatching to parameter, status, sync pointer, transfer, link, mmap-sync, and state commands.

Mmap dispatch selects status, control, or data mapping by page offset. Status/control mappings are allowed only on coherent architectures and may be disabled by explicit-sync or sync-applptr flags. Data mappings validate access mode, configured mmap access, DMA size, and page offsets before invoking a driver mmap callback or the default DMA mapping/fault handler.

## Dependencies

This file depends on Linux file, mm, compat, module, waitqueue, PM QoS, DMA, vmalloc, uio, and bitops facilities. It depends heavily on ALSA card, control, timer, minor, PCM, and parameter headers. It includes `pcm_local.h`, conditionally includes `pcm_param_trace.h` for debug parameter tracing, and includes `pcm_compat.c` under `CONFIG_COMPAT`. It calls many driver callbacks in `struct snd_pcm_ops`: `open`, `close`, `hw_params`, `hw_free`, `prepare`, `trigger`, `mmap`, `page`, `ioctl`, and `sync_stop`.

## Integration Points

- `pcm_lib.c` supplies generic ioctls, pointer updates, appl_ptr updates, transfer loops, silence filling, interval math, and constraint registration.
- `pcm_memory.c` supplies managed DMA buffer allocation and release.
- `pcm_misc.c` supplies format widths, linearity checks, and silence behavior used in constraints and runtime setup.
- `pcm_timer.c` supplies timer lifecycle and notification support.
- ALSA userspace reaches this file through `/dev/snd/pcmC*D*p` and `/dev/snd/pcmC*D*c` file operations and the `SNDRV_PCM_IOCTL_*` ABI.
- Low-level drivers integrate by providing `struct snd_pcm_ops`, hardware capability fields in `runtime->hw`, and optional managed DMA buffer metadata.

## Risks

- Lock ordering is complex: linked groups, self stream locks, nonatomic mutex mode, buffer mutexes, and the global link rwsem must be kept in the intended order to avoid deadlocks.
- The linked-stream action model changes multiple substreams and may partially execute driver triggers before rollback; each transition's undo/post behavior is safety-critical.
- `hw_params` clears DMA memory and may allocate or free buffers while blocking user data access; misuse of `buffer_accessing` could race with read/write or mmap.
- `snd_pcm_sync_ptr()` and compat sync pointer paths update `appl_ptr` from userspace and must preserve boundary and explicit-sync semantics.
- Mmap status/control mappings are architecture and protocol-version sensitive; enabling them with non-coherent buffers can expose stale status/control data.
- Drain waits after temporarily releasing locks while linked streams may close; the code caches selected runtime fields to reduce use-after-free risk.
- Old API and 32-bit compat conversions preserve ABI layout, so mask shifts and boundary recalculation are regression-prone.

## Test/Build Signals

Build coverage should include `CONFIG_COMPAT`, `CONFIG_PM`, `CONFIG_SND_SUPPORT_OLD_API`, `CONFIG_SND_PCM_TIMER`, `CONFIG_SND_DEBUG`, coherent and non-coherent mmap configurations, and `CONFIG_MMU` disabled where supported. Runtime signals include successful open contention handling, `HW_REFINE/HW_PARAMS/SW_PARAMS/PREPARE/START/DRAIN/DROP` ioctl sequences, linked playback start/stop synchronization, pause/resume and suspend/resume behavior, mmap status/control/data mapping fallbacks, read/write and vector I/O for interleaved/noninterleaved access, poll wakeups, fasync delivery, managed-buffer hw_params/hw_free loops, old/compat ioctl behavior, and absence of lockdep reports.
