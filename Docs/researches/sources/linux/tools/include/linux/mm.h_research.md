# Research: sources/linux/tools/include/linux/mm.h

## Purpose
Provides minimal memory-management constants and address translation stubs for tools builds.

## Important APIs/data structures
`PAGE_SHIFT`, `PAGE_SIZE`, `PAGE_MASK`, `PHYS_ADDR_MAX`, `PAGE_ALIGN`, `PAGE_ALIGN_DOWN`, `__va`, `__pa`, `__pa_symbol`, `pfn_to_page`, `phys_to_virt`, `virt_to_phys`, `totalram_pages_inc`, `totalram_pages_add`, and `early_pfn_to_nid`.

## Control flow
Address translation helpers are identity-style casts. Total RAM update helpers are no-ops, and early PFN node lookup always returns node 0.

## Dependencies
Includes `linux/align.h`, `linux/mmzone.h`, and `linux/sizes.h`.

## Integration points
Lets kernel-derived code compile when it needs page constants or simple physical/virtual conversion placeholders.

## Risks
The address translations are not real kernel mappings. NUMA and memory accounting behavior is stubbed.

## Test/build signals
Compile users and unit-check page alignment macros; do not treat translation helpers as hardware-valid.
