# Research: sources/linux/drivers/char/apm-emulation.c

## Purpose
`apm-emulation.c` emulates the legacy `/dev/apm_bios` and `/proc/apm` interfaces on systems that use the modern Linux PM core instead of an APM BIOS. It translates PM notifier events into APM events, coordinates userspace suspend acknowledgements, and runs a small kernel thread (`kapmd`) to process queued power-management events.

## Important APIs and Data Structures
- `struct apm_queue` is the fixed-size ring buffer for per-user and global event queues.
- `struct apm_user` tracks one open `/dev/apm_bios` file descriptor, including reader/writer/superuser flags and suspend state.
- `enum apm_suspend_state` models the full suspend acknowledgement state machine for writable APM clients.
- The file operations are `apm_read()`, `apm_poll()`, `apm_ioctl()`, `apm_open()`, and `apm_release()`.
- Exported entry points are `apm_get_power_status` (function pointer) and `apm_queue_event()`.

## Control Flow
- Module init optionally honors the `apm=` boot parameter, starts the `kapmd` thread, creates `/proc/apm`, registers misc device `apm_bios`, and registers a PM notifier.
- Readers consume queued APM events from their per-file ring buffer. If a suspend event is read, `apm_read()` moves that user from `SUSPEND_PENDING` to `SUSPEND_READ`.
- `APM_IOC_SUSPEND` is overloaded in `apm_ioctl()`: if the caller previously read a suspend event it acts as an acknowledgement, otherwise it initiates a suspend via `pm_suspend(PM_SUSPEND_MEM)`.
- `apm_suspend_notifier()` bridges core PM events to the APM state machine. On suspend/hibernation prepare it queues events to privileged read/write clients and waits up to five seconds for acknowledgements; on resume it queues resume events and wakes acking threads.
- `kapmd()` processes globally queued events such as low battery, suspend requests, and critical suspend by forwarding them to readers or invoking `pm_suspend()`.

## Dependencies
- Depends on the miscdevice layer, procfs/seq_file, PM notifier chain, freezer-aware waits, kernel threads, capabilities, and APM header types.
- It does not implement power-state transitions itself; it relies on the generic PM core and on optional platform power-status callbacks.

## Integration Points
- `/dev/apm_bios` and `/proc/apm` are the public compatibility interfaces.
- `apm_queue_event()` lets other kernel code feed events to `kapmd`.
- `apm_get_power_status` is an externally supplied callback for populating `/proc/apm`.

## Risks
- The suspend ack state machine is concurrency-heavy: it mixes atomic counters, a global mutex, wait queues, and list iteration over open file descriptors.
- The five-second timeout means misbehaving userspace can delay but not block suspend forever; that is a compatibility tradeoff.
- `wait_event_interruptible()` and freezer-aware loops around suspend acknowledgements are subtle and could regress into spurious wakeups or busy looping.

## Test/Build Signals
- Build/runtime signals include successful creation of `apm_bios`, `/proc/apm`, and the `kapmd` thread.
- There are no direct tests; correctness shows up as expected APM event delivery and successful suspend/resume when legacy userspace participates.
- The file includes boot-parameter parsing for non-module builds, which is a useful configuration signal but not a runtime test.
