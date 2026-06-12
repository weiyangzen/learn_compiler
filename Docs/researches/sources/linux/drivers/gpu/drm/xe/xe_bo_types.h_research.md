# Research: sources/linux/drivers/gpu/drm/xe/xe_bo_types.h

## Purpose
`xe_bo_types.h` defines the concrete `struct xe_bo` layout used by the Xe buffer-object implementation. It extends `struct ttm_buffer_object` with Xe-specific placement, VM, GGTT, pinning, mapping, purgeability, SVM, PXP, and compression metadata.

## Important APIs/Data Structures
- `struct xe_bo` embeds `struct ttm_buffer_object ttm` as its base.
- `backup_obj` and `parent_obj` support pinned VRAM save/restore during suspend and remove.
- `flags`, `vm`, `tile`, `placements[]`, and `placement` describe ownership and allowed/current memory locations.
- `ggtt_node[]`, `vmap`, and `kmap` track GGTT mappings and CPU mappings.
- `pinned_link` links BOs into global early/late/external pinned lists.
- Optional procfs client fields link BOs to DRM client accounting.
- `attr.atomic_access`, `pxp_key_instance`, SVM `devmem_allocation`, `vram_userfault_link`, `min_align`, and `ccs_cleared` carry cross-subsystem state.
- `purgeable` stores locked state, VMA count, and WILLNEED holders for memory pressure behavior.

## Control Flow
`xe_bo_init_locked()` initializes this structure before TTM activation. Pinning paths place `pinned_link` on device lists. Move and fault paths consult placement, caching, VM, CCS, and purgeability fields. Destroy paths unwind GGTT nodes, VM refs, client refs, userfault links, and backup relationships.

## Dependencies
The type depends on Linux `iosys_map`, DRM GPU SVM/pagemap, TTM BO/device/placement, and Xe device/GGTT types. It references several forward-declared Xe structures to avoid broad header inclusion.

## Integration Points
Every BO-facing module uses this definition through `xe_bo.h`. It is central to `xe_bo.c`, `xe_bo_evict.c`, VM bind/fault code, GGTT mapping, devmem/SVM, PXP encryption, and client fdinfo accounting.

## Risks
Several fields have strict locking expectations not enforced by the type system. `purgeable` must be protected by the BO reservation lock, `pinned_link` by `xe->pinned.lock`, and GGTT/userfault lists by their owning locks. Lifetime cycles around backup/parent BOs require matching put paths.

## Test/Build Signals
Any ABI/layout changes affect the whole Xe driver at compile time. Runtime validation relies on lockdep assertions in `xe_bo.c` and suspend/resume or memory-pressure tests that exercise backup, pinning, and purgeability fields.
