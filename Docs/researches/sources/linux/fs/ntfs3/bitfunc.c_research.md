# Research: sources/linux/fs/ntfs3/bitfunc.c

## Purpose
This file provides optimized helpers to verify whether a little memory bitmap range is entirely clear or entirely set.

## Important APIs/Data Structures
The public APIs are `are_bits_clear(const void *lmap, size_t bit, size_t nbits)` and `are_bits_set(const void *lmap, size_t bit, size_t nbits)`. Static `fill_mask` and `zero_mask` tables handle partial-byte leading and trailing ranges.

## Control Flow
Both functions compute the starting byte and bit offset, handle a partial first byte, align to `sizeof(size_t)`, scan whole machine words, scan remaining full bytes, then test the final partial byte. The clear version rejects any nonzero bit; the set version requires every covered bit to be one.

## Dependencies
The file includes `<linux/types.h>` and local `ntfs_fs.h` for constants such as `MINUS_ONE_T`. It assumes bitmap memory can be read in aligned `size_t` chunks after the explicit alignment step.

## Integration Points
`bitmap.c` uses these helpers to verify free and used cluster ranges in on-disk bitmap windows. They are low-level support for allocator correctness and bitmap consistency checks.

## Risks
The functions operate on raw memory and depend on correct range bounds from callers. Word-size behavior differs between 32-bit and 64-bit builds, so alignment and `MINUS_ONE_T` handling must remain portable. A bug here would directly corrupt allocator decisions by misclassifying used or free clusters.

## Test/Build Signals
Unit-style tests should check zero-length ranges, single-bit ranges, unaligned starts, byte boundaries, word boundaries, trailing partial bytes, all-zero maps, all-one maps, and mixed maps on 32-bit and 64-bit builds.
