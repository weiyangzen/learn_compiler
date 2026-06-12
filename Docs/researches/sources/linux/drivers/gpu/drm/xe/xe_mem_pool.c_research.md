# Research: sources/linux/drivers/gpu/drm/xe/xe_mem_pool.c

## Purpose
`xe_mem_pool.c` implements a DRM MM suballocator backed by a GGTT-pinned, CPU-mapped Xe BO, with optional shadow BO support for atomic-style updates.

## Important APIs/Data Structures
The private `struct xe_mem_pool` contains a `drm_mm` allocator, active BO, optional shadow BO, swap mutex, CPU address, and iomem flag. Public APIs initialize the pool, synchronize or swap shadow state, retrieve GPU/CPU addresses, allocate/insert/free nodes, flush writes and sync reads for iomem mappings, and dump allocator state.

`struct xe_mem_pool_node` from the types header embeds a `drm_mm_node`; `node_to_pool()` recovers the owning pool from `sa_node.mm`.

## Control Flow
`xe_mem_pool_init()` allocates the pool, creates and maps the backing BO, sets `cpu_addr` either directly to the BO map or to a kernel shadow buffer for iomem mappings, optionally initializes a same-size shadow BO and mutex, initializes `drm_mm` over `size - guard`, and registers a managed cleanup action.

Insertion uses `drm_mm_insert_node()`, freeing removes the node and frees the wrapper. For iomem mappings, clients write to the CPU buffer and call `xe_mem_pool_bo_flush_write()` to copy into the BO; reads call `xe_mem_pool_bo_sync_read()`. Shadow helpers copy full or per-node contents to the shadow BO and can swap active/shadow BOs under `swap_guard`.

## Dependencies
The file depends on DRM managed allocation, DRM MM, Xe BO creation/pin/map helpers, `xe_map`, tile printing/assertion helpers, and MI command definitions through included headers.

## Integration Points
Consumers needing small GPU-visible allocations can create a tile-local pool and suballocate nodes. The optional shadow BO supports command-buffer update patterns where clients prepare a copy, swap BOs, and keep CPU address state consistent.

## Risks
The pool assumes node ownership through `drm_mm_node.mm`; passing an uninserted or freed node to `node_to_pool()` is invalid. Shadow operations require callers to hold `swap_guard`. Iomem mappings allocate a separate CPU buffer and require explicit flush/sync, so missing calls can leave GPU or CPU views stale.

## Test/Build Signals
Runtime signals include successful backing BO and optional shadow BO allocation, `drm_mm` insertion success or `-ENOSPC`, and correct dump output from `drm_mm_print()`. Lockdep-specific code exercises `swap_guard` ordering when `CONFIG_PROVE_LOCKING` is enabled.
