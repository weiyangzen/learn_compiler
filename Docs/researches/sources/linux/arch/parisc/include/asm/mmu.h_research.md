# Research: sources/linux/arch/parisc/include/asm/mmu.h

## Purpose
Defines the minimal PARISC `mm_context_t` or MMU context wrapper used by the core memory-management code.

## Important APIs/Data Structures
The file is intentionally thin and mostly acts as a forwarding shim or manifest rather than owning a large API surface.

## Control Flow
Mostly type layout; context-switch and page-table code interpret the stored context fields elsewhere.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Included by scheduler/MM code and by `mmu_context.h` helpers.

## Risks
Even small layout changes can break TLB context tracking and address-space switches.

## Test/Build Signals
Signals are correct task context switching and stable user/kernel address-space behavior.
