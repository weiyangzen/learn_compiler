# Research: sources/linux/kernel/trace/trace_snapshot.c

## Purpose
`trace_snapshot.c` manages tracing snapshot buffers, max-latency trace buffers, conditional snapshots, boot-time snapshot allocation, tracefs snapshot files, and ftrace `snapshot` filter commands.

## Important APIs/Data Structures
- Boot parameters are handled by `boot_alloc_snapshot()` for `alloc_snapshot` and `boot_snapshot()` for `ftrace_boot_snapshot`.
- Snapshot APIs include `tracing_snapshot_instance()`, `tracing_snapshot_cond()`, `tracing_cond_snapshot_data()`, `tracing_alloc_snapshot_instance()`, `free_snapshot()`, `tracing_arm_snapshot()`, `tracing_disarm_snapshot()`, `tracing_snapshot_alloc()`, `tracing_snapshot_cond_enable()`, and `tracing_snapshot_cond_disable()`.
- Max-trace APIs include `update_max_tr()`, `update_max_tr_single()`, and `trace_create_maxlat_file()`.
- File operations include `snapshot_fops`, `snapshot_raw_fops`, and `tracing_max_lat_fops`.
- Dynamic ftrace snapshot commands use `snapshot_probe_ops`, `snapshot_count_probe_ops`, and `ftrace_snapshot_cmd`.

## Control Flow
Snapshot allocation mirrors the main trace buffer sizing and sub-buffer order. Taking a snapshot validates NMI, allocation, mmap, and active latency-tracer restrictions, then swaps or copies buffers under interrupt-disabled `max_lock` protection. Conditional snapshots arm the snapshot trigger, install a `cond_snapshot` update callback, and only swap when that callback accepts the supplied data.

The tracefs `snapshot` file supports writing `0` to free the snapshot, `1` to allocate and snapshot, and other values to clear the snapshot buffer. Per-CPU snapshot writes use `smp_call_function_single()` when CPU buffer swapping is supported. Raw snapshot reads redirect buffer reads to the snapshot buffer after lockdown and busy checks.

Boot allocation records requested trace array names and marks matching arrays for snapshot allocation. `ftrace_boot_snapshot()` walks trace arrays after boot and snapshots those with allocated snapshot buffers. Dynamic ftrace `snapshot` commands arm snapshots and register function probes, optionally with per-IP counts.

## Dependencies
The file depends on trace array internals, ring buffer resize/swap/reset APIs, tracefs file operations, ftrace function probe commands, fsnotify and irq_work for max-latency notifications, boot setup parsing, and trace type locks.

## Integration Points
Latency tracers call `update_max_tr()` or `update_max_tr_single()` to preserve maximum-latency traces. Users interact through tracefs `snapshot`, raw snapshot files, `tracing_max_latency`, boot parameters, and ftrace filter commands such as `:snapshot`.

## Risks
- Snapshot and mmap use are mutually exclusive; `snapshot_trigger_lock`, `mapped`, and `snapshot` counters must prevent races.
- `update_max_tr()` requires interrupts disabled and an allocated snapshot; misuse can trigger warnings or lose max traces.
- Conditional snapshot callbacks run under `max_lock`, so they must avoid calling APIs that take the same lock.
- Error paths around arming/disarming snapshot triggers must keep counts balanced.
- Per-CPU swap can fail with `-EBUSY` during commit or resize and records a diagnostic instead of a snapshot.

## Test/Build Signals
Build coverage depends on `CONFIG_TRACER_MAX_TRACE`, `LATENCY_FS_NOTIFY`, `CONFIG_DYNAMIC_FTRACE`, and `CONFIG_RING_BUFFER_ALLOW_SWAP`. Runtime signals include tracefs snapshot command behavior, `tracing_max_latency` reads/writes, ftrace `snapshot` command registration, and boot snapshot messages in trace buffers.
