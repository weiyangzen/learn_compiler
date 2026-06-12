# Research: sources/linux/arch/arc/lib/memcpy-700.S

## Purpose
Implements `memcpy()` optimized for ARC700/ARCompact, preferring aligned word copies and dropping to bytewise copying for small or misaligned cases.

## Important APIs/Data Structures
- Exports `memcpy`.
- Uses ARC loop registers (`lp_count`) and a split between `.Lcopy_bytewise` and the aligned word-copy path.

## Control Flow
- Merges source and destination alignment/length checks to decide whether a word-copy path is safe.
- The fast path copies in 8-byte chunks via paired word loads/stores, then patches the final partial word with endian-specific masking.
- The fallback path copies bytewise using a smaller zero-overhead loop.

## Dependencies
- Requires ARC700 instruction set behavior and endianness macros.
- Selected only for `CONFIG_ISA_ARCOMPACT`.

## Integration Points
- Wired into the ARC lib build as the ARCompact `memcpy`.
- Serves broad kernel memory-copy use sites where overlap is not expected.

## Risks
- Final-partial-word merge logic is endian-sensitive and nontrivial.
- Like any `memcpy`, overlap is undefined; callers must use `memmove` semantics elsewhere.

## Test/Build Signals
- Runtime validation should cover aligned and unaligned pointers, short copies, and lengths that leave 1-3 trailing bytes.
- Assembly/link success for ARCompact is the main build signal.
