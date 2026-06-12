# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_gem.c

## Purpose
This file implements Etnaviv GEM buffer object management. It handles shmem and userptr object creation, page pinning, scatter-gather tables, CPU mmap/fault handling, GPU IOMMU mappings, vmap, cache maintenance, wait/prep/fini operations, debugfs description, and object destruction.

## Important APIs/Data Structures
Key APIs include `etnaviv_gem_get_pages`, `etnaviv_gem_put_pages`, `etnaviv_gem_mmap_offset`, `etnaviv_gem_mapping_get`, `etnaviv_gem_mapping_unreference`, `etnaviv_gem_vmap`, `etnaviv_gem_cpu_prep`, `etnaviv_gem_cpu_fini`, `etnaviv_gem_wait_bo`, `etnaviv_gem_free_object`, `etnaviv_gem_obj_add`, `etnaviv_gem_new_handle`, `etnaviv_gem_new_private`, and `etnaviv_gem_new_userptr`. Core structures are `struct etnaviv_gem_object`, `struct etnaviv_vram_mapping`, `struct etnaviv_gem_ops`, shmem/userptr ops tables, and `drm_gem_object_funcs`.

## Control Flow
Object creation validates cache flags, allocates an Etnaviv object, initializes locks/lists, attaches GEM funcs, and then either initializes a shmem GEM object or a private/userptr object. Page access lazily gets pages through the object ops, builds an SG table, and maps it for DMA when caching flags require. GPU mapping looks for an existing mapping in the target MMU context, handles races with reaped mappings, pins pages, allocates or reuses mapping records, and calls the IOMMU mapper. CPU prep ensures pages exist, waits or tests reservation fences, then syncs cached objects for CPU access; fini syncs back for device access. Freeing warns if active, removes from global GEM list, unmaps all VRAM mappings, releases object-specific resources, releases GEM core state, and frees memory.

## Dependencies
The file depends on DRM GEM and PRIME helpers, shmem, DMA mapping and reservation objects, Linux vmalloc/vmap and GUP APIs, Etnaviv MMU/GPU helpers, UAPI cache/wait flags, and the driver-private GEM list.

## Integration Points
Ioctls in `etnaviv_drv.c` call creation, mmap offset, CPU prep/fini, userptr, and wait helpers. Submit code uses mapping acquisition and release to bind BOs into per-file MMU contexts. PRIME support calls the GEM object funcs in this file and `etnaviv_gem_prime.c`. Debugfs uses `etnaviv_gem_describe_objects`.

## Risks
Cache coherency is complex because cached BOs require explicit DMA syncs and the comments warn about DMA API limitations with concurrent CPU/device access. Userptr pages are long-term pinned and restricted to the creating mm. Mapping reuse races require both object and MMU locks. Object destruction must not occur while GPU-active or with in-use mappings. `etnaviv_gem_put_pages` is currently a placeholder, so page lifetime is effectively object-lifetime for normal paths.

## Test/Build Signals
Build signals include DRM GEM object funcs and DMA reservation APIs. Runtime signals include successful GEM_NEW and GEM_USERPTR handles, mmap page faults inserting PFNs, CPU_PREP waits honoring fences/timeouts, correct cache sync behavior, object listings in debugfs, and no warnings for active object destruction or CPU_FINI without prep in valid userspace.
