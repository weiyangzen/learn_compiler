# Research: sources/linux/arch/sparc/include/asm/ttable.h

## Purpose
The SPARC64 trap-table assembly macro library used to build the exception vector table.

## Important APIs/Data Structures
- Key macros/constants: `BOOT_KERNEL`, `CLEAN_WINDOW`, `TRAP`, `TRAP_7INSNS`, `TRAP_SAVEFPU`, `TRAP_NOSAVE`, `TRAP_NOSAVE_7INSNS`, `TRAPTL1`, and 70 more.

## Control Flow
This file is itself the trap dispatch recipe. Assembly includes it to stamp out vector entries, each macro arranges window cleanup and state save rules, and the resulting table branches into the selected low-level trap handlers.

## Dependencies
- Direct includes: `<asm/utrap.h>`, `<asm/pil.h>`, `<asm/thread_info.h>`.
- Most dependencies are architectural: consumers need matching SPARC configuration, register semantics, and subsystem expectations.

## Integration Points
Its integration point is the assembly trap-table build, making it a contract between C-visible thread layout and handwritten trap entry code.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Trap-frame and register-window layout changes have especially high blast radius because both C and assembly code consume them.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it.
