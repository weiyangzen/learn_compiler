# Research: sources/linux/arch/parisc/include/asm/unistd.h

## Purpose
Wraps the generated syscall numbers with PA-RISC-specific inline syscall machinery and legacy syscall feature selections.

## Important APIs/Data Structures
Important macros/constants include `_ASM_PARISC_UNISTD_H_`, `__NR_Linux_syscalls`, `SYS_ify`, `__IGNORE_fadvise64`, `K_CALL_CLOB_REGS`, `K_INLINE_SYSCALL`, `K_LOAD_ARGS_0`, `K_LOAD_ARGS_1`, `K_LOAD_ARGS_2`, `K_LOAD_ARGS_3`.

## Control Flow
Most of the logic is preprocessor-driven. The header expands inline syscall wrappers by loading arguments into PA-RISC call-clobbered registers, emitting the gateway branch-and-link sequence, and then exposing `syscall0` through `syscall5` convenience macros to callers.

## Dependencies
Direct dependencies visible in the file include `uapi/asm/unistd.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
