# Research: sources/linux/drivers/dma-buf/sync_debug.h

## Purpose
`sync_debug.h` is the shared internal contract for the software sync timeline implementation. It defines the core timeline and point structures that are consumed by both the execution logic (`sw_sync.c`) and observability helpers (`sync_debug.c`, `sync_trace.h`).

## Important APIs/Data Structures
- `struct sync_timeline`: reference-counted timeline object with:
  - `context` for dma-fence namespace allocation,
  - `value` as the current signaled sequence value,
  - `pt_tree` / `pt_list` for active fence ordering,
  - `lock` guarding active-point state,
  - `sync_timeline_list` for global debug membership.
- `struct sync_pt`: wraps a `struct dma_fence`, RB/list links, and `ktime_t deadline`.
- `dma_fence_parent()`: converts a fence’s external lock pointer back into its owning timeline.
- Declarations for `sw_sync_debugfs_fops`, `sync_timeline_debug_add()`, and `sync_timeline_debug_remove()`.

## Control Flow
- The header itself has no executable logic beyond `dma_fence_parent()`, but it defines the ownership model used everywhere else:
  - timelines own active points,
  - points embed fences,
  - debug code links timelines into a global list,
  - fence callbacks recover the parent timeline through `extern_lock`.

## Dependencies
- Core kernel containers: list, rbtree, spinlock.
- DMA-fence core and sync-file public APIs.
- UAPI sync-file definitions for userspace-facing structures elsewhere in the subsystem.

## Integration Points
- `sw_sync.c` allocates and mutates these structures directly.
- `sync_debug.c` depends on the list/tree layout for debug iteration.
- `sync_trace.h` traces `struct sync_timeline` state using these field names.

## Risks
- The inline `dma_fence_parent()` assumes software sync fences always use the timeline lock as `extern_lock`; misuse with other fence types would be invalid.
- Fields like `value`, `pt_tree`, and `pt_list` are documented as lock-protected, so readers must preserve those invariants.

## Test/Build Signals
- This header is a build-time dependency only.
- Correctness signals come indirectly from successful builds of `sw_sync.c`, `sync_debug.c`, and tracing support that consume these definitions.
