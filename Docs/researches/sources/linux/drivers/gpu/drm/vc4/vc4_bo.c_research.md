# Research: sources/linux/drivers/gpu/drm/vc4/vc4_bo.c

## Purpose
Implements VC4 GEM buffer object management for contiguous DMA-backed BOs, kernel BO caching, userspace purgeable BO handling, mmap/export restrictions, tiling metadata, debugfs stats, and BO labeling.

## Important APIs/Data Structures
- `vc4_create_object()`, `vc4_bo_create()`, and `vc4_bo_dumb_create()` allocate BOs for kernel, V3D, shader, dumb, and other users.
- `vc4_free_object()` returns eligible BOs to the kernel cache or destroys them.
- `vc4_bo_inc_usecnt()` and `vc4_bo_dec_usecnt()` coordinate hardware use with MADV purgeability.
- Ioctls include create BO, mmap BO, create shader BO, set/get tiling, and label BO.
- `vc4_bo_cache_init()` and its managed destroy action initialize labels, locks, timers, and cache cleanup.

## Control Flow
- New BO allocation first tries the kernel cache by exact page size, then DMA allocation, then purges kernel cache and userspace purgeable cache before final failure.
- Freeing removes purgeable entries, rejects cache for imported/named/purged objects, resets mutable fields, adds cacheable BOs to size and time lists, and trims old cache entries.
- MADV purge flow tracks DONTNEED BOs in a purgeable list, unmaps and frees backing DMA memory when purged, and returns SIGBUS on faults after purge.
- Shader BO creation copies userspace shader data, zeros trailing cached memory, validates shader content, and only then creates the GEM handle.

## Dependencies
- Depends on DRM GEM DMA helpers, PRIME dma-buf export, DRM VMA/mmap helpers, VC4 validation and V3D bin BO helpers, locks/timers/workqueues, and VC4 UAPI structs.

## Integration Points
- Core VC4 driver object from the Makefile; used by render submission, dumb buffers, shader validation, debugfs, PRIME export, and userspace ioctls.

## Risks
- BO cache and purgeable lists are protected by different locks; lock ordering around `purgeable.lock`, `madv_lock`, and `bo_lock` is critical.
- Cached BOs may contain stale data, so userspace-visible allocations must zero memory unless explicitly safe.
- Generation guard rejects VC5-plus paths; callers must avoid using this legacy BO manager on newer hardware generations.
- Exported or validated shader BOs have special restrictions to avoid writable shader mappings and unsafe dma-buf exposure.

## Test/Build Signals
- Build signals include successful linkage with VC4 UAPI, GEM DMA, and validation helpers.
- Runtime/test signals include passing VC4 ioctls, correct `bo_stats` debugfs output, no leaked labels at cache destroy, and SIGBUS on mmap access to purged BOs.
