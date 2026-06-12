# Research: sources/linux/include/drm/drm_vma_manager.h

## Purpose
`drm_vma_manager.h` declares the DRM VMA offset manager used to allocate fake page offsets for buffer objects so mmap can identify and authorize mappings.

## Important APIs/Data Structures
Macros define architecture-dependent fake offset ranges: `DRM_FILE_PAGE_OFFSET_START` and `DRM_FILE_PAGE_OFFSET_SIZE`. `struct drm_vma_offset_file` tracks per-file access grants; `struct drm_vma_offset_node` contains a lock, DRM MM node, rb-tree of allowed files, and driver-private pointer; `struct drm_vma_offset_manager` contains a lock and DRM MM address space. APIs initialize/destroy managers, lookup/add/remove offset nodes, allow or revoke file access, check access, and inline helpers perform exact lookup, lookup locking, node reset, start/size/address access, unmap, and TTM-style access verification.

## Control Flow
Drivers reset a node, add it to a manager with a page count, grant access to DRM files, expose the byte offset to userspace, verify mmap access, unmap userspace mappings when needed, then revoke/remove on teardown.

## Dependencies
The header depends on `drm_mm`, Linux mm/address-space helpers, rbtrees, rwlocks, and DRM file-private tags.

## Integration Points
This manager sits between GEM/TTM buffer objects and file `mmap` handling, including TTM `verify_access()` callbacks and unmap operations through the file mapping.

## Risks
Lookup locks are read locks in atomic context and must only protect extended lookups. Calling reset on an allocated node leaks state. Removing while unmapping is not internally synchronized. Access grants are per `drm_file`, so missing revoke can expose mappings to the wrong client.

## Test/Build Signals
Tests should cover manager range initialization, add/remove, exact and in-node lookup, byte offset generation, allow-once behavior, revoke, mmap access verification, unmap on allocated and unallocated nodes, and 32-bit versus 64-bit offset constants.
