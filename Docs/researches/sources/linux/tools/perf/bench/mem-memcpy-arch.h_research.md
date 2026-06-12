# Research: sources/linux/tools/perf/bench/mem-memcpy-arch.h

## Purpose
This header declares architecture-specific memcpy benchmark functions for the memory benchmark when x86_64 support is enabled.

## Important APIs/Data Structures
- Under `HAVE_ARCH_X86_64_SUPPORT`, it defines `MEMCPY_FN(fn, init, fini, name, desc)` to emit function prototypes.
- Includes `mem-memcpy-x86-64-asm-def.h`, which supplies the x86_64 memcpy variants.

## Control Flow
There is no runtime flow. The header expands macro rows from the definition file into prototypes, then undefines the macro.

## Dependencies
It depends on the surrounding build defining `HAVE_ARCH_X86_64_SUPPORT` and on the including C file having suitable declarations for `size_t` and function pointer usage.

## Integration Points
`mem-functions.c` includes this header before constructing the memcpy function table, ensuring x86_64 assembly routines have prototypes when they are inserted into the table.

## Risks
The macro contract must match the rows in `mem-memcpy-x86-64-asm-def.h`. Non-x86_64 builds intentionally expose no architecture-specific prototypes.

## Test/Build Signals
Build signal is successful compilation of `mem-functions.c` with x86_64 assembly variants enabled. Runtime signal is availability of `x86-64-unrolled` and `x86-64-movsq` in `perf bench mem memcpy --function help`.
