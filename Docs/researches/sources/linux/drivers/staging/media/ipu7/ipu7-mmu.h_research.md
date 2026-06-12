# Research: sources/linux/drivers/staging/media/ipu7/ipu7-mmu.h

## Purpose
This header defines IPU7/IPU7P5/IPU8 MMU, UAO, and ZLX register offsets/counts plus the runtime MMU data structures and public MMU API. It is the shared contract between hardware variant setup, DMA mapping code, and ISYS/PSYS runtime power management.

## Important APIs/Data Structures
- `ISYS_MMID` and `PSYS_MMID` identify MMU users.
- `IPU7_*`, `IPU7P5_*`, and `IPU8_*` macros describe MMU block offsets, stream counts, L1/L2 block-size register locations, UAO plane counts, and ZLX offsets/counts.
- `MMU_REG_*` and `ZLX_REG_*` define register offsets used by hardware init and TLB invalidation.
- `struct ipu7_mmu_info` stores page tables, dummy mappings, aperture limits, page-size bitmap, lock, and DMA mapping domain pointer.
- `struct ipu7_mmu` stores per-MMU hardware descriptors, MMID, device, mapping domain, trash-buffer state, ready lock, and TLB invalidate callback.
- Public prototypes expose init/cleanup, hardware init/cleanup, map/unmap, and IOVA-to-physical lookup.

## Control Flow
The header has no executable logic. Its constants parameterize `ipu7-mmu.c` and hardware variant tables, while its structures persist across device lifetime and runtime PM transitions.

## Dependencies
It includes Linux DMA/list/spinlock/type headers and forward-declares hardware variant, device, page, MMU, and MMU info structures where possible.

## Integration Points
`ipu7-mmu.c` implements the declared API. ISYS runtime PM calls hardware init/cleanup through this interface. IPU7 DMA code can access `struct ipu7_mmu_info` through the DMA mapping domain and call map/unmap/invalidate operations.

## Risks
Variant-specific stream counts and register offsets must match hardware; errors can corrupt MMU setup across all DMA clients. The public structs expose internal page-table state to other local code, which increases coupling. Aperture constants and secure/non-secure address widths must remain aligned with firmware memory layout.

## Test/Build Signals
Build should catch missing register definitions and struct field mismatches. Runtime validation is successful DMA mapping on IPU7/IPU7P5/IPU8 variants, TLB invalidation without timeout, and no MMU IRQ faults during capture.
