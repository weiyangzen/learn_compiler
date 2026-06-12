# Research: sources/linux/arch/sparc/include/asm/sfp-machine_64.h

## Purpose
The SPARC64 soft-float machine description used by the generic software floating-point core.

## Important APIs/Data Structures
- Key macros/constants: `_FP_W_TYPE_SIZE`, `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_I_TYPE`, `_FP_MUL_MEAT_S`, `_FP_MUL_MEAT_D`, `_FP_MUL_MEAT_Q`, `_FP_DIV_MEAT_S`, and 19 more.
- Exported or inline entry points: `wc`.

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
- There is explicit 32-bit versus 64-bit split behavior here, so parity bugs across the two variants are a realistic maintenance risk.

## Test/Build Signals
This is a SPARC64 header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
