# Research: sources/linux/drivers/gpu/drm/drm_vma_manager.c

## Purpose
This file implements DRM's VMA offset manager. It allocates fake page offsets for GEM or driver memory objects so userspace can `mmap` them through a single DRM device address space, and it tracks per-file access permissions for each mapped node.

## Important APIs/Data Structures
Exported APIs are `drm_vma_offset_manager_init`, `drm_vma_offset_manager_destroy`, `drm_vma_offset_lookup_locked`, `drm_vma_offset_add`, `drm_vma_offset_remove`, `drm_vma_node_allow`, `drm_vma_node_allow_once`, `drm_vma_node_revoke`, and `drm_vma_node_is_allowed`. The core data structures are `struct drm_vma_offset_manager`, `struct drm_vma_offset_node`, `struct drm_mm_node`, and per-node `struct drm_vma_offset_file` entries stored in an rb-tree keyed by `struct drm_file *`.

## Control Flow
Manager initialization creates an rwlock and a page-based `drm_mm` address space. Adding a node takes the manager write lock and inserts an unallocated `drm_mm_node`; removal takes the same lock and clears the node storage. Lookup is caller-locked and walks the `drm_mm` interval tree to find the closest node whose range fully spans the requested page range. Access control preallocates a permission entry, then under the node write lock either increments an existing refcount or inserts a new rb-node. Revocation decrements and frees entries when their count reaches zero. Permission checks traverse the node rb-tree under a read lock.

## Dependencies
The implementation depends on Linux rbtrees, slab allocation, spin/rw locks, DRM MM range allocation, and DRM VMA manager public helpers. It uses page units, not byte units, for manager offsets and sizes.

## Integration Points
DRM GEM mmap helpers use this manager to allocate and validate object mmap offsets. Drivers call allow/revoke when a file descriptor gains or loses access to an object. `drm_vma_offset_lookup_locked` supports weak-reference lookup patterns where the caller takes the lookup lock before attempting to pin the containing object.

## Risks
Using more than one offset manager for a single address space can break linear VM teardown. Callers must remove all nodes before destroying the manager and revoke all allowed file entries before destroying a node, or leaks and stale access state can result. Lookup does not itself pin objects; callers must handle lifetime safely.

## Test/Build Signals
Build signals are exported VMA manager symbols and `drm_mm` integration. Runtime signals include non-overlapping mmap offsets, `-ENOMEM` from failed node permission allocation, correct `-EACCES` behavior from callers when `drm_vma_node_is_allowed` is false, and empty `drm_mm` state before manager destruction.
