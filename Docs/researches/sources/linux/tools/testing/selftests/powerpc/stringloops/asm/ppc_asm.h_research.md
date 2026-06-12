# Research: sources/linux/tools/testing/selftests/powerpc/stringloops/asm/ppc_asm.h

## Purpose
Local assembly compatibility shim mapping kernel-style PowerPC macros into selftest symbol names. This file has 34 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `A`, `test_ ## A`. Key macros/constants: `_PPC_ASM_H`, `r1`, `_GLOBAL`, `_GLOBAL_TOC`, `CFUNC`, `CONFIG_ALTIVEC`, `R14`, `R15`, `R16`, `R17`, `R18`, `R19`, `R20`, `R21`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: `ppc-asm.h`. Additional dependencies: local assembly compatibility shims and libc reference string routines.

## Integration Points
Integrates imported PowerPC string assembly with C comparison harnesses so optimized routines can be checked against libc semantics under kselftest.

## Risks
randomized buffers and page-boundary cases must avoid undefined reads while still covering alignment edges.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header.
