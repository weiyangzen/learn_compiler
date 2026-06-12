# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/mem_64.S

## Purpose
Provides 64-bit PowerPC memory helper routines used by the memmove validator, including memset-width helpers and backwards memcpy.

## Important APIs/Data Structures
Exports `__memset16`, `__memset32`, `__memset64`, and `backwards_memcpy` through `_GLOBAL`; uses errno, ppc_asm, processor, and KASAN shims.

## Control Flow
The routines perform width-specific stores and reverse-direction copying for overlapping memory regions.

## Dependencies
Depends on kernel-style asm shims and the copyloops Makefile linking it with `memmove_validate.c`.

## Integration Points
Integrated into the `memmove_64` target together with `memcpy_64.S` and `memcpy_stubs.S`.

## Risks
Overlap handling is sensitive to direction and alignment. ABI register mistakes can corrupt validator state.

## Test/Build Signals
Build emits `memmove_64`; runtime success means the C validator observed correct memmove behavior across offset combinations.
