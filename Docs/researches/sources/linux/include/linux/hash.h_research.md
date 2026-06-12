# Research: sources/linux/include/linux/hash.h

## Purpose
This header provides fast integer, long, 64-bit, and pointer hashing helpers based on multiplicative hashing.

## Important APIs/Data Structures
Constants `GOLDEN_RATIO_32`, `GOLDEN_RATIO_64`, and `GOLDEN_RATIO_PRIME` select word-size-specific multipliers. Functions and macros include `__hash_32_generic()`, `hash_32()`, `hash_64_generic()`, `hash_long()`, `hash_ptr()`, and `hash32_ptr()`. Architecture-specific overrides may come from `<asm/hash.h>`.

## Control Flow
Callers pass a value and requested number of hash bits. The helpers multiply by a golden-ratio-derived odd constant and return the high bits. Pointer hashing casts to unsigned long and uses word-size hashing; `hash32_ptr()` folds a pointer to 32 bits without full hashing.

## Dependencies
The header depends on architecture types, compiler annotations, `BITS_PER_LONG`, and optional `CONFIG_HAVE_ARCH_HASH` overrides.

## Integration Points
Kernel hash tables and subsystem-specific hash maps use these helpers directly or through `hash_min()` in `hashtable.h`.

## Risks
`bits` must be in a sensible range for the output type. `hash32_ptr()` is explicitly only folding, not strong hashing. Architecture overrides must match generic behavior enough to satisfy hash self-tests.

## Test/Build Signals
Build signals include 32-bit and 64-bit word-size branches and optional architecture hash support. Runtime/test signals include `lib/test_hash.c` comparing generic and arch-optimized implementations.
