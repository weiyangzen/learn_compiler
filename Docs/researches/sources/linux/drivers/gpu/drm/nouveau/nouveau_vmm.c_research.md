# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_vmm.c

## Purpose
Implements legacy Nouveau VMA/VMM helpers for BO-backed GPU virtual mappings outside the newer UVMM VM_BIND path.

## Important APIs/data structures
Exports `nouveau_vma_new()`, `nouveau_vma_del()`, `nouveau_vma_find()`, `nouveau_vma_map()`, `nouveau_vma_unmap()`, `nouveau_vmm_init()`, and `nouveau_vmm_fini()`. `struct nouveau_vma` tracks VMM, refcount, address, mapped memory, and optional fence.

## Control flow
`nouveau_vma_new()` reuses an existing BO/VMM mapping or allocates one, obtains VMM space through `nvif_vmm_get()`, and maps immediately when the BO is non-system memory with matching page size. Deletion decrements refs, releases VMM space, unlinks from the BO list, and frees. Map/unmap wrap `nouveau_mem_map()` and `nvif_vmm_unmap()`.

## Dependencies
Depends on NVIF VMM, Nouveau BO/memory helpers, TTM placement resource state, and Nouveau SVM finalization.

## Integration points
Used by fence buffers, channel setup, BO validation/migration, and client VMM lifecycle code. `nouveau_vmm_init()` constructs an unmanaged NVIF VMM under the client's MMU object.

## Risks
Refcount/list pairing is manual; a missed `nouveau_vma_del()` leaks VMM space. Immediate map behavior depends on resource memory type and page-size match, so BO moves must keep mappings coherent.

## Test/build signals
Build depends on NVIF VMM and Nouveau memory map APIs. Runtime checks include channel creation, fence BO mapping, BO migration, and VMM teardown without leaked allocations.
