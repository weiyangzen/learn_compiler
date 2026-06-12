# Research: sources/linux/arch/sparc/include/asm/sbi.h

## Purpose
Register map and inline control helpers for the SPARC SBI interrupt and system-bus interface block.

## Important APIs/Data Structures
- Key macros/constants: `SBI_CID`, `SBI_CTL`, `SBI_STATUS`, `SBI_CFG0`, `SBI_CFG1`, `SBI_CFG2`, `SBI_CFG3`, `SBI_STB0`, and 8 more.
- Important data structures/types: `sbi_regs`.

## Control Flow
Most control flow is indirect. Other SPARC MM, trap, scheduler, or driver code includes this header to obtain constants, inlines, or extern declarations, and the actual runtime sequence is shaped by whichever subsystem consumes those definitions.

## Dependencies
- Direct includes: `<asm/obio.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Inline assembly and register constraints are a major portability/build risk; small syntax or register-name changes can break the header immediately.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
