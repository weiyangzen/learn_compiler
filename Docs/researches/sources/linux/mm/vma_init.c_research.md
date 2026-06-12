# Research: sources/linux/mm/vma_init.c

## Purpose

`vma_init.c` owns initialization, allocation, duplication, and freeing of `struct vm_area_struct` instances. It is shared between MMU and NOMMU configurations and centralizes the slab cache used for VMA objects.

## Important APIs/Data Structures

- `vm_area_cachep` is the private slab cache for `struct vm_area_struct`.
- `vma_state_init()` creates the VMA slab cache with hardware-cache alignment, panic-on-failure, RCU type safety, accounting, and a free-pointer offset stored in `vm_freeptr`.
- `vm_area_alloc(struct mm_struct *mm)` allocates a new VMA and initializes it with `vma_init()`.
- `vm_area_dup(struct vm_area_struct *orig)` duplicates an existing VMA and initializes clone-specific lock/list/NUMA/name state.
- `vm_area_free(struct vm_area_struct *vma)` releases per-VMA resources and returns the object to the slab cache.
- `vm_area_init_from()` copies the fields that define a VMA's semantic state from source to destination.
- Optional PFNMAP tracking helpers duplicate and release `pfnmap_track_ctx` when `__HAVE_PFNMAP_TRACKING` is enabled.

## Control Flow

Boot initialization calls `vma_state_init()`, which creates the cache named `vm_area_struct`. Regular allocation calls `kmem_cache_alloc()` and then `vma_init()` to bind the new VMA to an mm and initialize baseline state.

Duplication allocates a raw VMA object, asserts exclusive writer access to mutable source fields, copies structural fields through `vm_area_init_from()`, duplicates PFNMAP tracking context if present, initializes the VMA lock, resets the anon-vma chain list, initializes NUMA balancing state, and duplicates the anonymous VMA name reference. If PFNMAP tracking duplication fails, the object is freed and `NULL` is returned.

Freeing asserts that the VMA is detached, releases NUMA state, anonymous name state, and PFNMAP tracking context, then frees the slab object.

## Dependencies

The file includes `"vma_internal.h"` and `"vma.h"`. It depends on slab allocation, VMA initialization helpers, VMA locks, anon-vma name helpers, NUMA VMA state helpers, optional PFNMAP tracking, and configuration-specific VMA fields such as swap readahead, NOMMU regions, and NUMA policy.

## Integration Points

All core VMA creation paths use these helpers, including mmap insertion, brk creation, mremap copy, split operations, and exec stack setup. Duplication is used where an existing VMA is split or copied and must carry file, policy, userfaultfd, page protection, private data, and optional architecture/configuration-specific state forward.

## Risks

The field-copy list must remain synchronized with `struct vm_area_struct` evolution. Missing a field can create subtle semantic differences between split/copied VMAs. Some copied data can race during `dup_mmap()`, and the file explicitly uses `data_race()` for the shared interval-tree data that will be reinitialized later. Reference ownership is not fully handled by raw field copy; callers are responsible for operations such as `get_file()`, policy duplication, anon-vma cloning, and vm_ops open hooks. Freeing requires the VMA to be detached.

## Test/Build Signals

Boot should fail loudly if the slab cache cannot be created because `SLAB_PANIC` is used. Build coverage should include configurations with `CONFIG_SWAP`, `CONFIG_NUMA`, `CONFIG_MMU` disabled, and `__HAVE_PFNMAP_TRACKING`. Runtime validation includes exclusive-writer assertions during duplication and detached-state assertions during free. Tests should cover split/copy/free paths, PFNMAP tracking reference limits, anonymous-name duplication, and error cleanup when duplication partially succeeds.
