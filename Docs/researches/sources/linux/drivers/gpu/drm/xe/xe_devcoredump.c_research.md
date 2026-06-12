# Research: sources/linux/drivers/gpu/drm/xe/xe_devcoredump.c

## Purpose
`xe_devcoredump.c` captures and exposes a first GPU hang snapshot through Linux devcoredump. It formats device, GT, GuC, queue, job, hardware engine, and VM state for later userspace reads, and provides ASCII85 blob printing for binary data.

## Important APIs/Data Structures
- `xe_devcoredump()` is the capture entry point for a faulty exec queue/job and reason string.
- `devcoredump_snapshot()` captures immediate state, initializes deferred work, and queues heavier capture.
- `xe_devcoredump_deferred_snap_work()` registers the devcoredump node, captures delayed VM/queue state under runtime PM/forcewake, formats data, and may retain a chunk buffer.
- `xe_devcoredump_read()` serves read requests, including chunk repopulation for very large dumps.
- `xe_devcoredump_snapshot_free()` and `xe_devcoredump_free()` release snapshot allocations and reset capture state.
- `xe_print_blob_ascii85()` emits word-aligned binary blobs in bounded lines.

## Control Flow
On the first hang, the device coredump mutex is taken, `captured` is set, the reason is allocated with atomic context constraints, and snapshots are collected or queued. Deferred work registers a devcoredump with a one-hour timeout, performs delayed captures, computes formatted size through a dry-run printer, allocates a read buffer, and either stores the full dump or a window. Reads flush deferred work, optionally hold runtime PM for large dumps, refill chunks when offsets move outside the current window, and copy data to userspace.

## Dependencies
The file depends on Linux devcoredump, ASCII85, workqueues, generated kernel release strings, DRM managed helpers, Xe PM/forcewake, GuC log/CT/capture, GuC submit queue snapshots, hardware engine snapshots, scheduler job snapshots, VM snapshots, and device snapshot printing from `xe_device.c`.

## Integration Points
`xe_device_probe()` calls `xe_devcoredump_init()`. GT reset/hang paths call `xe_devcoredump()`. The formatted output includes `xe_device_snapshot_print()` and many component snapshot printers. Device wedge/debugging workflows consume the resulting sysfs devcoredump data.

## Risks
The first-failure-only policy intentionally drops later hangs until release. Capture runs partly in crash/signaling-sensitive contexts, so allocation flags and deferred work boundaries matter. Large dump chunking has offset math and buffer lifetime risk. Snapshot ownership spans many subsystems, so all free paths must stay synchronized with capture fields.

## Test/Build Signals
Build should cover `CONFIG_DEV_COREDUMP` on/off. Runtime hang-injection should verify one coredump is created, repeated hangs do not overwrite it, reads work across offsets, release frees memory, and ASCII85 output remains bounded and word-alignment warnings appear as expected.
