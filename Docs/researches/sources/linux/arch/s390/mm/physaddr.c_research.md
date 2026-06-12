# Research: sources/linux/arch/s390/mm/physaddr.c

## Purpose
Defines the s390 implementation of `__phys_addr()`, converting a kernel virtual address to a physical address with architecture-specific safety checks.

## Important APIs/Data Structures
- Single exported API: `__phys_addr(unsigned long x, bool is_31bit)`.
- Uses `VIRTUAL_BUG_ON()` to reject vmalloc/module addresses and, for 31-bit callers, physical addresses that exceed 31 bits.
- Delegates the raw translation to `__pa_nodebug()`.

## Control Flow
The function first verifies the input is not from vmalloc/module space, then computes the physical address, and finally applies an extra 31-bit-range assertion when requested. If any invariant is violated, the architecture bug machinery triggers.

## Dependencies
- Generic MM debug helpers and s390 page macros.
- Kernel virtual-memory layout knowledge via `is_vmalloc_or_module_addr()`.

## Integration Points
- Exported for code paths that need a checked virtual-to-physical translation with optional 31-bit constraints.
- Serves as a thin architecture wrapper around the generic `__pa` machinery.

## Risks
- The function assumes callers pass only directly mapped kernel addresses; misuse on other address classes is fatal by design.
- The 31-bit mode guard matters for legacy interfaces and must stay aligned with their expectations.

## Test/Build Signals
- Tiny file with no conditional build logic beyond generic MM debug support.
- Validation is mostly through catching misuse early via `VIRTUAL_BUG_ON()` rather than via dedicated tests.
