# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_vmm.h

## Purpose
Declares the legacy Nouveau VMM and VMA structures plus mapping lifecycle helpers.

## Important APIs/data structures
`struct nouveau_vma` stores the owning `nouveau_vmm`, reference count, BO list node, GPU address, mapped `nouveau_mem`, and optional fence. `struct nouveau_vmm` stores owning client, embedded `nvif_vmm`, and SVM state pointer. Public functions create, find, map, unmap, delete, initialize, and finalize these objects.

## Control flow
Users allocate or ref a VMA with `nouveau_vma_new()`, map/unmap around BO memory state, and release with `nouveau_vma_del()`. VMM init/fini wrap NVIF VMM construction and SVM cleanup.

## Dependencies
Depends on `<nvif/vmm.h>` and forward declarations for Nouveau BO and memory objects.

## Integration points
Included by legacy fence/channel and BO-management files needing per-BO GPU addresses.

## Risks
The header exposes mutable fields directly; callers must preserve list/refcount invariants and avoid using `addr == ~0ULL` as a valid GPU address.

## Test/build signals
Compile signal is type compatibility with NVIF VMM and Nouveau BO definitions; runtime signal is successful allocation/release of per-channel VMA users.
