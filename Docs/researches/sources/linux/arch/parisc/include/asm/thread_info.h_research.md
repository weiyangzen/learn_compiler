# Research: sources/linux/arch/parisc/include/asm/thread_info.h

## Purpose
Defines the PA-RISC `thread_info` layout, stack sizing rules, and the thread-flag bit assignments consumed by entry and scheduling code.

## Important APIs/Data Structures
Notable data structures include `thread_info`. Important macros/constants include `_ASM_PARISC_THREAD_INFO_H`, `INIT_THREAD_INFO`, `THREAD_SIZE_ORDER`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `THREAD_SHIFT`, `TIF_SYSCALL_TRACE`, `TIF_SIGPENDING`, `TIF_NEED_RESCHED`, `TIF_POLLING_NRFLAG`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Direct dependencies visible in the file include `asm/processor.h`, `asm/special_insns.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
