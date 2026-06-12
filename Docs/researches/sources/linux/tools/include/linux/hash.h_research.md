# Research: sources/linux/tools/include/linux/hash.h

## Purpose
Implements multiplicative integer and pointer hash helpers using kernel golden-ratio constants.

## Important APIs/data structures
`GOLDEN_RATIO_32`, `GOLDEN_RATIO_64`, `hash_long`, `__hash_32`, `hash_32`, `hash_64`, `hash_ptr`, and `hash32_ptr`.

## Control flow
32-bit hashing multiplies by the 32-bit golden ratio and returns high bits. 64-bit hashing uses a 64-bit multiply on 64-bit-long targets or folds through 32-bit hashing otherwise. Pointer hashing casts to unsigned long and delegates to `hash_long`.

## Dependencies
Includes `asm/types.h` and `linux/compiler.h`; may include `asm/hash.h` when `CONFIG_HAVE_ARCH_HASH` is set.

## Integration points
Used by `linux/hashtable.h` and other hash table users in the tools subset.

## Risks
`hash32_ptr` is explicitly only a fold, not a strong hash. Output depends on word size and optional architecture overrides.

## Test/build signals
Unit tests should verify bucket range for bit counts and stable expected values for generic paths on 32- and 64-bit builds.
