# Research: sources/linux/tools/testing/selftests/powerpc/stringloops/asm/ppc-opcode.h

## Purpose
Local opcode macro shim for vector compare instructions used by copied PowerPC string assembly. This file has 35 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Key macros/constants: `_ASM_POWERPC_PPC_OPCODE_H`, `stringify_in_c`, `ASM_CONST`, `PPC_INST_VCMPEQUD_RC`, `PPC_INST_VCMPEQUB_RC`, `__PPC_RC21`, `___PPC_RA`, `___PPC_RB`, `___PPC_RS`, `___PPC_RT`, `VCMPEQUD_RC`, `VCMPEQUB_RC`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: local assembly compatibility shims and libc reference string routines.

## Integration Points
Integrates imported PowerPC string assembly with C comparison harnesses so optimized routines can be checked against libc semantics under kselftest.

## Risks
randomized buffers and page-boundary cases must avoid undefined reads while still covering alignment edges.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header.
