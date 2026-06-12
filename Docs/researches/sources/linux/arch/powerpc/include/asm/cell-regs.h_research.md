# Research: sources/linux/arch/powerpc/include/asm/cell-regs.h

## Purpose
Declares Cell page-table entry bit definitions for on-chip I/O mappings and pulls in Cell PMU register names.

## Important APIs/data structures
The `CBE_IOPTE_*` macros describe permission, coherency, ordering, cache hint, real-page-number mask, and IOID fields in Cell I/O PTEs. The file also imports `asm/cell-pmu.h`.

## Control flow
This header contributes constants only. Callers assemble or decode I/O PTE values by OR-ing field macros and masking with `CBE_IOPTE_RPN_Mask` or `CBE_IOPTE_IOID_Mask`.

## Dependencies
Depends on `asm/cell-pmu.h` for shared Cell register naming.

## Integration points
Used by Cell MMU/IOMMU and system-device code that maps or inspects CBE on-chip I/O address translations.

## Risks
These are raw 64-bit encodings; mixing incompatible ordering or permission flags would produce invalid or subtly incorrect mappings. The mask names imply caller-side shifting and validation.

## Test/build signals
The main build signal is inclusion by Cell mapping code. Runtime validation comes from successful I/O access and correct coherency/ordering behavior on Cell platforms.
