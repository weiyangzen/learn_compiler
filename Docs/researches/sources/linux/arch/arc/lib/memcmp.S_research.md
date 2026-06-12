# Research: sources/linux/arch/arc/lib/memcmp.S

## Purpose
Provides an ARC assembly implementation of `memcmp()` optimized for aligned word comparisons while retaining bytewise fallback for short or unaligned inputs.

## Important APIs/Data Structures
- Exports one entry point: `memcmp`.
- Uses endianness-dependent aliases `WORD2` and `SHIFT` to normalize difference extraction logic.
- Employs zero-overhead loops (`lpne`) and separate aligned versus bytewise paths.

## Control Flow
- Detects whether source pointers and length allow a word-at-a-time loop.
- In the aligned path it compares paired words, then isolates the first differing byte to synthesize the signed return value.
- ARCv2 includes extra loop-structure adjustments because a branch cannot be the last instruction of a zero-overhead loop.
- Falls back to a bytewise loop for small or unaligned ranges.

## Dependencies
- Depends on ARC assembler calling conventions and endianness macros.
- Tuned for ISA differences such as ARCv2 loop restrictions.

## Integration Points
- Selected unconditionally by `arch/arc/lib/Makefile`.
- Serves generic kernel consumers of `memcmp()`.

## Risks
- Return-value synthesis is endian-sensitive and tricky around first-difference detection.
- ARCv2 loop-placement constraints make control flow less obvious and easier to break during maintenance.

## Test/Build Signals
- Build signal is successful assembly under both endian modes and ARC ISA targets.
- Runtime tests should cover zero-length, aligned/unaligned, equal, and first-byte/late-byte difference cases.
