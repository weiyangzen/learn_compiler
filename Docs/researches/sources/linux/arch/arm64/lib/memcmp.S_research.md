# Research: sources/linux/arch/arm64/lib/memcmp.S

## Purpose
This file implements the optimized ARM64 `memcmp` routine for lexicographic comparison of two byte sequences.

## Important APIs/Data Structures
The exported API is `memcmp`, implemented by `__pi_memcmp`. The key internal data flow uses 64-bit and 32-bit loads plus endian-aware byte ordering before producing the standard negative, zero, or positive result.

## Control Flow
The function first handles the common case of eight or more bytes, comparing words and advancing until a mismatch or the final tail. On mismatch it endian-normalizes the differing chunk and derives a sign-only result through compare/set/negate logic. Short ranges use 4-byte and then byte-at-a-time loops.

## Dependencies
It depends on ARM64 assembler support and is part of the always-built lib object list in [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This is a core architecture string/memory primitive exported to the kernel and aligned stylistically with the other hand-written assembly routines in this directory.

## Risks
The main risks are endian mistakes in mismatch handling and returning only `-1/0/1` rather than a raw byte difference where callers might assume C-library semantics. The implementation intentionally canonicalizes the sign, so that behavior must remain expected by in-kernel callers.

## Test/Build Signals
Signals are successful export and correct ordering for equal ranges, early mismatches, tail mismatches, and mixed-endian builds.
