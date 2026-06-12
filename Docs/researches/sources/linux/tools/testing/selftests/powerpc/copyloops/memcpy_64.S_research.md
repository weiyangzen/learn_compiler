# Research: sources/linux/tools/testing/selftests/powerpc/copyloops/memcpy_64.S

## Purpose
Contains the baseline 64-bit PowerPC memcpy implementation imported from kernel code for validation.

## Important APIs/Data Structures
Uses `SELFTEST_CASE`, `_GLOBAL` remapped symbol `memcpy`, kernel asm shims, feature/KASAN compatibility includes, and copy-loop labels for alignment and tail handling.

## Control Flow
The routine copies memory using size- and alignment-aware loops and returns the destination pointer according to memcpy semantics.

## Dependencies
Depends on export, processor, ppc_asm, asm-compat, feature-fixups, and KASAN shim headers.

## Integration Points
Built into `memcpy_64_t*` and also linked with `memmove_64` support.

## Risks
Endian and alignment paths differ by selftest case. Because it replaces libc `memcpy` in the test link, symbol naming must be controlled carefully.

## Test/Build Signals
Build creates `memcpy_64_t0..t2`; runtime validation checks copies over offsets, lengths, and redzones.
