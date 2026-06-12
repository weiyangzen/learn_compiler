# Research: sources/linux/drivers/gpu/drm/xe/xe_devcoredump_types.h

## Purpose
`xe_devcoredump_types.h` defines the state stored for Xe device coredumps, including the first crash snapshot and the live coredump object embedded in `struct xe_device`.

## Important APIs/Data Structures
- `struct xe_devcoredump_snapshot` records timestamps, process identity, reason string, affected GT, deferred work, GuC log/CT snapshots, exec queue snapshot, hardware engine snapshots, job snapshot, GuC capture matched node, VM snapshot, and preformatted read buffer state.
- `struct xe_devcoredump` wraps a mutex, `captured` first-failure flag, and snapshot.

## Control Flow
At hang time, fast snapshot fields are populated and deferred work is queued for heavier capture. Reads use the nested `read` buffer/chunk fields. Release frees all snapshot-owned allocations and clears the coredump object for future first-failure capture.

## Dependencies
The file depends on Linux `ktime`, `mutex`, workqueue declarations through included headers, and Xe hardware engine types. It forward-declares Xe device/GT and snapshot component types.

## Integration Points
`xe_devcoredump.c` owns allocation, printing, deferred capture, and freeing of this state. Device-level wedging and reset paths rely on these structures to preserve the first hang for diagnostics.

## Risks
Ownership is spread across many snapshot providers. Missing a free or clearing fields too early can leak memory or break devcoredump reads. The single `matched_node` assumption relies on one hardware-engine capture per event.

## Test/Build Signals
Runtime signal is successful creation, readback, and release of coredump data after a forced hang. Memory leak detection should cover repeated capture/release cycles.
