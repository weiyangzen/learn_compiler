# Research: sources/linux/arch/powerpc/lib/memcpy_64.S

## Purpose
This file implements the generic 64-bit PowerPC `memcpy`, with runtime feature-fixup dispatch to a Power7-optimized version and distinct handling for big-endian and little-endian builds.

## Important APIs/Data Structures
The public API is the exported `memcpy` symbol, plus its KASAN export alias. Important machinery includes feature-fixup sections at entry, the `SELFTEST_CASE` switch for fixup testing, and separate aligned/unaligned source and destination paths.

## Control Flow
At entry, feature fixups can redirect to `memcpy_power7` on supported systems. The little-endian fallback is intentionally simple and expected to be runtime-replaced. The big-endian body saves the destination for return, checks for short copies, aligns the destination, optionally chooses different logic when unaligned doubleword loads are supported, and then executes aligned or source-reconstruction loops. Short tails use CR-bit decomposition for 8/4/2/1-byte pieces. The function always returns the original destination pointer.

## Dependencies
It depends on `asm/feature-fixups.h`, PowerPC alignment/endianness rules, and KASAN symbol wrappers.

## Integration Points
This is the normal PPC64 `memcpy` backend and the dispatch front-end for `memcpy_power7.S`. It complements `mem_64.S`, which owns `memset` and `memmove`.

## Risks
The file's little-endian path is explicitly described as a temporary runtime-replaced implementation, so correctness depends on feature fixups running as expected. The optimized body is also not overlap-safe by design.

## Test/Build Signals
The object is part of `obj64-y`, exports both regular and KASAN symbols, and contains selftest knobs specifically for feature-fixup validation.
