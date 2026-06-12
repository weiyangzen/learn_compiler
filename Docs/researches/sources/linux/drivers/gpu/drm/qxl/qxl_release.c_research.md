# Research: sources/linux/drivers/gpu/drm/qxl/qxl_release.c

## Purpose
This file manages QXL releases: fixed-size command slots allocated from pinned release BOs, release IDs, BO dependency lists, DMA fences, reservation/validation, release mapping, and release cleanup after host completion.

## Important APIs/data structures
- Release slot constants define 256-byte drawable/cursor releases and 128-byte surface releases within page-sized release BOs.
- `qxl_release_alloc()` assigns IDs through `qdev->release_idr`.
- `qxl_release_list_add()` tracks BO dependencies and references.
- `qxl_release_reserve_list()` reserves all BOs through `drm_exec` and validates them.
- `qxl_alloc_release_reserved()` and `qxl_alloc_surface_release_reserved()` allocate release records and slot storage.
- `qxl_release_map()` and `qxl_release_unmap()` map release payloads.
- `qxl_release_fence_buffer_objects()` installs a DMA fence on dependent BOs.

## Control flow
Allocation creates a release, increments release count, selects a per-type current release BO, allocates or advances a slot, writes release info, and adds the release BO to the dependency list. Reservation walks all BOs with `drm_exec`, validates placement and surface IDs, and reserves fence slots. Completion cleanup is driven by command-ring garbage collection calling `qxl_release_free()`.

## Dependencies
The file depends on IDR, spinlocks, mutexes, TTM validation, DMA fences, DMA reservation objects, tracepoints, QXL BO helpers, command OOM notifications, and surface ID deallocation.

## Integration points
Draw, image, ioctl, display cursor, and surface command paths allocate releases here before pushing command or cursor rings through `qxl_cmd.c`. Garbage collection in `qxl_cmd.c` frees releases by ID.

## Risks
Release BOs are pinned because comments describe them as too complex to evict. Fence context uses high bits to avoid conflicts and notes this would break if dma-buf export were truly supported. Error paths must unwind `drm_exec` and BO lists exactly once.

## Test/build signals
Correct behavior shows bounded release count, fences signaled after host completion, no release ID leaks, and successful reservation of multi-BO execbuffer dependencies.
