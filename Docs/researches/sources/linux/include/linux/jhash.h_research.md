# Research: sources/linux/include/linux/jhash.h

## Purpose
`jhash.h` provides Linux-adapted Jenkins lookup3 hash helpers for 32-bit hash table keys. It supports byte streams, arrays of 32-bit words, and one/two/three-word fast paths.

## Important APIs and Data Structures
The main macros are `jhash_size(n)`, `jhash_mask(n)`, `__jhash_mix()`, `__jhash_final()`, and `JHASH_INITVAL`. Public inline functions are `jhash()`, `jhash2()`, `jhash_3words()`, `jhash_2words()`, and `jhash_1word()`.

## Control Flow
`jhash()` initializes three accumulator words with length and seed, consumes 12-byte chunks using unaligned 32-bit loads, applies the reversible mix, then handles the tail with fallthrough cases before final mixing. `jhash2()` does the same for arrays of `u32` in three-word chunks. Small fixed-word helpers route through `__jhash_nwords()`.

## Dependencies
The header depends on `linux/bitops.h` for `rol32()` and `linux/unaligned.h` for safe unaligned reads. It uses standard Linux integer typedefs and `fallthrough` annotations from compiler infrastructure.

## Integration Points
Subsystem hash tables can use these helpers for non-cryptographic bucket selection. `jhash_mask()` is intended for power-of-two bucket arrays. The `initval` seed allows incremental or namespace-specific hash variation.

## Risks
The result is endian-dependent and not cryptographically secure. It is unsuitable for attacker-controlled hash flooding where secret-keyed hashing is required. Tail fallthrough must remain intentional, and callers must supply correct byte lengths or word counts.

## Test/Build Signals
Build coverage comes from any subsystem including `jhash.h`. Functional signals are stable bucket distribution and no alignment faults on strict-alignment architectures. Hash-table tests should verify power-of-two masking and seeded lookup consistency.
