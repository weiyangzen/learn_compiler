# Research: sources/linux/drivers/gpu/drm/xe/xe_migrate_doc.h

## Purpose
`xe_migrate_doc.h` is a kernel-doc narrative for the Xe migrate layer. It documents why the layer exists, the special migration VM layout, bind job structure, copy/clear job structure, and future cleanup directions.

## Important APIs/Data Structures
The file does not declare executable APIs. Its important concepts are the migrate engine per GT, the special migration VM, reserved physical pages for dynamic BO/page-table mappings, identity-mapped VRAM, and the split-batch job model used for binds and copies/clears.

## Control Flow
The documented flow says bind jobs use two batches: one to update the migration VM page structure to point at target page-table BOs, and another to write the actual page-table updates after a ring-originated TLB invalidation. Copy and clear jobs similarly use one batch to map the BO ranges into migration VM slots and a second batch to copy or clear data.

## Dependencies
The document describes dependencies on the migration VM, migrate engine, page-table BOs, `drm_suballoc`-managed pages for user bind operations, and ring-based TLB invalidation. It does not include other headers beyond its own guard.

## Integration Points
This documentation ties together the implementation in `xe_migrate.c`, VM bind code, BO eviction/move paths, and page-table update logic. It is intended for developers working on migrate-layer behavior rather than for direct compilation users.

## Risks
Documentation can drift from implementation. In particular, the file mentions future work around identity-mapped VRAM and sysmem mappings, while the implementation already has additional paths for large-page SRAM mappings, CCS metadata, USM, and memory-copy instructions.

## Test/Build Signals
There is no direct build or test behavior beyond header inclusion. Useful validation is consistency between this documentation and KUnit/runtime behavior in `xe_migrate.c`, especially around maximum copy/clear sizes and the two-batch TLB invalidation model.
