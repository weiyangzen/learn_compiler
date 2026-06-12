# Research: sources/linux/drivers/gpu/drm/drm_suballoc.c

## Purpose

This file implements a fence-aware range suballocator for DRM drivers. It manages subranges within a fixed-size address space, delays reuse behind DMA fences, and provides blocking allocation that waits for suitable space or relevant fences.

## Important APIs/Data Structures

`struct drm_suballoc_manager` tracks total size, default alignment, the current hole cursor, an ordered allocation list, per-queue fence lists, and a waitqueue. `struct drm_suballoc` stores manager pointer, start/end offsets, ordered/fence list nodes, and an optional fence.

Exported APIs include `drm_suballoc_manager_init()`, `drm_suballoc_manager_fini()`, `drm_suballoc_alloc()`, `drm_suballoc_insert()`, `drm_suballoc_new()`, `drm_suballoc_free()`, and debugfs-only `drm_suballoc_dump_debug_info()`.

## Control Flow

Allocation starts from the current hole, frees signaled allocations after the hole, attempts aligned placement, and if that fails advances to the nearest signaled allocation after the hole. If no immediate progress is possible, it waits for the oldest fences from the per-context buckets or waits on the manager waitqueue until space or a fence becomes available.

Freeing either removes the suballocation immediately if no unsignaled fence is supplied, or attaches a fence, links the suballocation into a fence bucket derived from fence context, and wakes waiters. Manager finalization tries to free signaled suballocations and logs an error if live allocations remain.

## Dependencies

The implementation depends on Linux lists, waitqueues, DMA fences, scheduler wait helpers, DRM printing, and the definitions in `drm_suballoc.h`. Debug dumping depends on `struct drm_printer`.

## Integration Points

Drivers can use this helper for ring-buffer-like GPU-visible memory ranges where reuse must wait for GPU completion fences. Debugfs code can call `drm_suballoc_dump_debug_info()` to inspect outstanding ranges and protecting fences.

## Risks

Callers must initialize the manager and keep external serialization expectations clear; this file uses `wq.lock` internally for allocator state. Alignment must be a power of two and per-allocation alignment cannot exceed the manager alignment. Finalization with unsignaled fences logs and clears anyway, indicating a lifetime bug in the caller.

## Test/Build Signals

Tests should cover aligned allocation, wraparound allocation, waiting for fences, interruptible and non-interruptible waits, immediate free, fenced free and later reuse, invalid size/alignment rejection, manager finalization with and without live allocations, and debug dump formatting under `CONFIG_DEBUG_FS`.
