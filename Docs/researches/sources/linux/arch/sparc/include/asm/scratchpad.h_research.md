# Research: sources/linux/arch/sparc/include/asm/scratchpad.h

## Purpose
Scratchpad register offsets shared between firmware, hypervisor, and the SPARC64 trap/memory-management code.

## Important APIs/Data Structures
- Key macros/constants: `SCRATCHPAD_MMU_MISS`, `SCRATCHPAD_CPUID`, `SCRATCHPAD_UTSBREG1`, `SCRATCHPAD_UTSBREG2`, `SCRATCHPAD_UNUSED1`, `SCRATCHPAD_UNUSED2`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: none; callers must arrive with the right basic type and platform context already available.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
