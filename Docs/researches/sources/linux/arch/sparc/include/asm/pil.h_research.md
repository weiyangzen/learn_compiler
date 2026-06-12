# Research: sources/linux/arch/sparc/include/asm/pil.h

## Purpose
Interrupt priority level assignments used by SPARC64 SMP, timers, and device interrupt dispatch.

## Important APIs/Data Structures
- Key macros/constants: `PIL_SMP_CALL_FUNC`, `PIL_SMP_RECEIVE_SIGNAL`, `PIL_SMP_CAPTURE`, `PIL_DEVICE_IRQ`, `PIL_SMP_CALL_FUNC_SNGL`, `PIL_DEFERRED_PCR_WORK`, `PIL_KGDB_CAPTURE`, `PIL_NORMAL_MAX`, and 1 more.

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
