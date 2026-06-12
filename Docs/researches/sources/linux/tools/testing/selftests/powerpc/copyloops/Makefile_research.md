# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/Makefile

## Purpose
Builds multiple 64-bit PowerPC copy-loop and memory routine validation binaries from kernel-derived assembly implementations.

## Important APIs/Data Structures
`TEST_GEN_PROGS` enumerates copyuser, memcpy, copy_mc, exception, and memmove tests. Pattern rules compile `.S` sources with `validate.c`, `exc_validate.c`, `memmove_validate.c`, `stubs.S`, and `../harness.c`, selecting symbols through `COPY_LOOP`, `SELFTEST_CASE`, `VMX_TEST`, or `TEST_MEMMOVE` macros.

## Control Flow
Generic rules are included, then custom targets compile each variant with 64-bit, Altivec, power4, and selftest include flags. Each target binds one assembly loop to one C validator.

## Dependencies
Depends on the local assembly/C files, copied kernel-style asm header shims, `../harness.c`, `../utils.c` for VMX, and PowerPC compiler/assembler support.

## Integration Points
Integrated as the `copyloops` PowerPC sub-suite and validates kernel copy/memory assembly in userspace.

## Risks
The build is architecture-specific and forces `-m64`; cross-compilers or non-PowerPC hosts may fail. Macro-selected symbols must match `_GLOBAL` remapping in `asm/ppc_asm.h`.

## Test/Build Signals
Build success emits all listed test binaries. Runtime pass/fail comes from validators checking byte-for-byte copies, redzones, overlap, and exception behavior.
