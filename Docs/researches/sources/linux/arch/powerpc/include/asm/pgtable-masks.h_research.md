# Research: sources/linux/arch/powerpc/include/asm/pgtable-masks.h

## Purpose
Defines architecture-independent Linux permission presets in terms of the low-level PowerPC `_PAGE_*` bits supplied by the active PTE format header.

## Important APIs/data structures
- Permission aliases `_PAGE_NA`, `_PAGE_NAX`, `_PAGE_RO`, `_PAGE_ROX`, `_PAGE_RW`, and `_PAGE_RWX`.
- Kernel presets `_PAGE_KERNEL_RO`, `_PAGE_KERNEL_ROX`, `_PAGE_KERNEL_RW`, and `_PAGE_KERNEL_RWX`.
- Linux page-protection values `PAGE_NONE`, `PAGE_EXECONLY_X`, `PAGE_SHARED*`, `PAGE_COPY*`, and `PAGE_READONLY*`.

## Control flow
This header is pure macro composition: the active PTE header defines primitive bits, then these macros derive reusable Linux protection combinations.

## Dependencies
Requires the including PTE header to define `_PAGE_BASE`, `_PAGE_READ`, `_PAGE_WRITE`, `_PAGE_EXEC`, `_PAGE_DIRTY`, and related flags.

## Integration points
Included by the CPU-specific PTE headers and indirectly consumed everywhere Linux page protections are constructed on PowerPC.

## Risks
Because it is shared across multiple MMU families, the assumptions about what `_PAGE_READ`, `_PAGE_WRITE`, and `_PAGE_EXEC` mean must stay valid for every included PTE format.

## Test/build signals
Signals include successful assembly of each PTE header and runtime correctness of common page-protection presets.
