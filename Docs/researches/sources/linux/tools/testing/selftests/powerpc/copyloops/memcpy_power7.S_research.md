# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/memcpy_power7.S

## Purpose
Contains Power7-optimized memcpy code using vector-friendly paths for userspace validation.

## Important APIs/Data Structures
Exports `memcpy_power7`, defines endian-specific `LVS`/`VPERM` macros, and uses `SELFTEST_CASE` to vary assembled paths.

## Control Flow
The function aligns source/destination, uses optimized block/vector copies where possible, handles tails, and returns the destination pointer.

## Dependencies
Depends on `asm/ppc_asm.h`, Altivec-capable compiler/assembler flags, and Makefile-selected `COPY_LOOP` macros.

## Integration Points
Built into `memcpy_p7_t*` tests in the copyloops suite.

## Risks
CPU/toolchain support and endian-specific vector permutation are key risks. Optimized paths can pass common sizes while failing boundary/tail cases.

## Test/Build Signals
Runtime validators cover many offsets and sizes; failures report data or redzone mismatches.
