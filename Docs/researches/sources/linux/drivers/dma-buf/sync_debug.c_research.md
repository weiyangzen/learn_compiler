# Research: sources/linux/drivers/dma-buf/sync_debug.c

## Purpose
`sync_debug.c` provides debugfs visibility for the software sync timeline implementation. It keeps a global list of active timelines and emits human-readable state for timelines and fences under `debugfs/sync`.

## Important APIs/Data Structures
- Global state: `dbgfs`, `sync_timeline_list_head`, `sync_timeline_list_lock`.
- `sync_timeline_debug_add()` / `sync_timeline_debug_remove()`: register and unregister timelines in the global list.
- `sync_info_debugfs_show()`: main seq-file dump routine.
- `sync_print_obj()` and `sync_print_fence()`: formatting helpers for timeline and fence state.

## Control Flow
- Timelines call `sync_timeline_debug_add()` when created and `sync_timeline_debug_remove()` when freed.
- `late_initcall(sync_debugfs_init)` creates the `sync` directory plus `info` and `sw_sync` files.
- Reading `info` acquires the global list lock, iterates timelines, and for each one briefly takes its per-timeline lock to print active points.
- Fence status is mapped to `"active"`, `"signaled"`, or `"error"` from `dma_fence_get_status_locked()`.

## Dependencies
- Debugfs and seq-file APIs.
- `sync_debug.h` for `struct sync_timeline` / `struct sync_pt`.
- `sw_sync_debugfs_fops` exported by `sw_sync.c`.
- DMA-fence timestamp/status bits for reporting signaled fences.

## Integration Points
- This file is the debug registration side of the software sync stack.
- `sw_sync.c` relies on it for lifecycle hooks and for publishing the userspace-facing debugfs entry.
- Operators inspecting synchronization issues use `debugfs/sync/info` rather than interacting with fences directly.

## Risks
- The debugfs files are created with `_unsafe()` helpers; comments justify this by saying the files are never removed.
- Output is best-effort observability only: the function prints the `"fences:"` header but does not enumerate a separate global fence list.
- Holding the global list lock while walking timelines limits concurrency during debug reads.

## Test/Build Signals
- `late_initcall()` is the main runtime registration signal.
- Successful use is observable by presence of `debugfs/sync/info` and `debugfs/sync/sw_sync`.
- No build metadata lives here; it is compiled as part of the dma-buf sync support path.
