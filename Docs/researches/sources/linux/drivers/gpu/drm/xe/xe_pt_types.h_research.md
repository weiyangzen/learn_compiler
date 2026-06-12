# Research: sources/linux/drivers/gpu/drm/xe/xe_pt_types.h

## Purpose
`xe_pt_types.h` defines page-table data structures, cache-level enums, PTE/PDE encoding callbacks, and staged update containers used by Xe VM page-table code.

## Important APIs/Data Structures
- `enum xe_cache_level` maps generic cache choices to PAT-index selection, including compression variants.
- `XE_VM_MAX_LEVEL` defines the maximum page-table level supported by Xe VM code.
- `struct xe_pt` is the page-table object with walker base, BO, level, live-entry count, rebind/compact flags, and optional debug address.
- `struct xe_pt_ops` provides platform-specific PTE/PDE encoding callbacks.
- `struct xe_pt_entry` pairs a child page table with the PTE value to write.
- `struct xe_vm_pgtable_update` describes writes into one page-table BO.
- `struct xe_vm_pgtable_update_op` groups updates for a single bind/unbind operation.
- `struct xe_vm_pgtable_update_ops` tracks all operations for a tile, deferred destruction, queue, page reclaim list, range fence interval, and wait/invalidation flags.

## Control Flow
No functions are implemented here. The structures are populated during prepare, consumed during run/commit/abort/fini, and shared across VM and migration code.

## Dependencies
The header includes Linux types, page reclaim declarations, and the generic Xe page-table walker. It forward-declares BO/device/VMA types.

## Integration Points
- `xe_pt.c` owns most mutation of these structures.
- VM code allocates/embeds update ops per tile and passes them through the page-table lifecycle.
- Migration and TLB invalidation code consume update descriptors.
- PAT/cache code maps `enum xe_cache_level` values into PTE encodings.

## Risks
- `entries[XE_VM_MAX_LEVEL * 2 + 1]` encodes an implementation assumption about the maximum number of shared-table updates per operation.
- `num_live` and staging/children pointers must stay consistent or page-table destruction and unbind killing can corrupt the tree.
- Boolean wait/invalidation fields change fence usage and TLB behavior; missed propagation can race execution.

## Test/Build Signals
- Compile coverage catches structure field drift across VM, migration, and page-table code.
- Debug VM builds can use the optional address field for diagnostics.
- Runtime bind/unbind stress and abort-path injection validate structural invariants.
