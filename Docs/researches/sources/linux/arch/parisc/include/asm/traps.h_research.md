# Research: sources/linux/arch/parisc/include/asm/traps.h

## Purpose
Declares the core trap, fatal exception, and page-fault helpers shared between PA-RISC entry code and C fault handlers.

## Important APIs/Data Structures
Notable data structures include `pt_regs`. Key callable interfaces are `die_if_kernel`, `parisc_acctyp`, `do_page_fault`, `handle_nadtlb_fault`. Important macros/constants include `__ASM_TRAPS_H`, `PARISC_ITLB_TRAP`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Dependencies are mostly architectural convention and nearby PA-RISC source files rather than direct include relationships within this file.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
