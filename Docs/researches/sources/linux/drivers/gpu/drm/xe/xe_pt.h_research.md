# Research: sources/linux/drivers/gpu/drm/xe/xe_pt.h

## Purpose
`xe_pt.h` declares the public Xe page-table management interface for creation, destruction, clearing, update operations, and PTE zapping.

## Important APIs/Data Structures
- `MAX_HUGEPTE_LEVEL` caps huge PTE support at the 1 GiB level.
- `xe_pt_write()` writes a 64-bit page-table entry into a mapped pagetable BO.
- `xe_pt_shift()` returns the address-size shift for a page-table level.
- `xe_pt_create()`, `xe_pt_populate_empty()`, `xe_pt_destroy()`, and `xe_pt_clear()` manage page-table object lifetime/content.
- `xe_pt_update_ops_prepare()`, `xe_pt_update_ops_run()`, `xe_pt_update_ops_fini()`, and `xe_pt_update_ops_abort()` expose the update lifecycle.
- `xe_pt_zap_ptes()` and `xe_pt_zap_ptes_range()` clear PTEs for VMA/SVM invalidation.

## Control Flow
The header defines the update lifecycle contract: prepare builds/stages updates under locks, run submits or performs updates and returns a fence, fini releases successful-operation resources, and abort unwinds prepared state on failure.

## Dependencies
It includes Linux types and `xe_pt_types.h`, then forward-declares the VM, tile, BO, VMA, SVM range, sync, and fence types it references.

## Integration Points
- VM operation code calls the update lifecycle per tile.
- Userptr/SVM invalidation paths use zapping helpers.
- PTE encoding is delegated to `struct xe_pt_ops` stored on the VM.

## Risks
- Callers must obey locking rules implied by the implementation; the header does not encode them in types.
- `xe_pt_update_ops_run()` returns a `dma_fence *` or `ERR_PTR`, so callers must distinguish both.
- `xe_pt_write()` assumes the caller supplies a valid mapped pagetable BO and qword index.

## Test/Build Signals
- Compile/link coverage validates signatures with VM users.
- Runtime VM bind/unbind and fault tests validate the lifecycle contract.
