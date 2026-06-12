# Research: sources/linux/include/linux/relay.h

## Purpose
This header declares the relay channel API used to stream high-volume kernel data through per-CPU or global relay buffers exposed as files. It defines channel state, buffer state, callbacks, exported operations, and fast inline write/reserve helpers.

## Important APIs/data structures
Core types are `struct rchan`, `struct rchan_buf`, `struct rchan_buf_stats`, and `struct rchan_callbacks`. Exported APIs include `relay_open`, `relay_close`, `relay_flush`, `relay_stats`, `relay_subbufs_consumed`, `relay_reset`, `relay_buf_full`, and `relay_switch_subbuf`. Inline writers are `relay_write`, `__relay_write`, `relay_reserve`, and `subbuf_start_reserve`.

## Control flow
Clients open a channel with callbacks that create/remove buffer files. Writers select the current CPU buffer, switch subbuffers when `offset + length` exceeds `subbuf_size`, copy data, and advance offsets. `relay_write` disables interrupts; `__relay_write` disables preemption; `relay_reserve` leaves synchronization to the caller.

## Dependencies
It depends on scheduler, timer, waitqueue, list, irq_work, fs, poll, kref, percpu, and basic type headers. Callback users must also integrate with a filesystem/debugfs-like file creation mechanism.

## Integration points
Relay integrates with tracing and logging subsystems that need efficient producer buffers and userspace readers. `relay_file_operations` exposes relay files, and `relay_prepare_cpu` hooks CPU hotplug when `CONFIG_RELAY` is enabled.

## Risks
Incorrect synchronization can corrupt per-CPU buffers. Callback failures affect file exposure. Oversized writes and full buffers update stats but may drop data. Consumers must account for subbuffer padding and consumed counts.

## Test/build signals
Signals include `CONFIG_RELAY` builds, relay channel open/close tests, per-CPU hotplug preparation, stress writes from interrupt and process context, userspace reads through relay files, and buffer-full/stat validation.
