# Research: sources/llvm-project/libc/src/__support/hash.h

## Purpose
Implements a portable non-cryptographic string/data hasher derived from aHash and intended to pass SMHasher-quality tests.

## Important APIs/Data Structures
- `folded_multiply(uint64_t, uint64_t)` multiplies to 128 bits and xors high/low halves.
- `read_little_endian<T>` and `read_small_values` load input bytes consistently across endian targets.
- `HashState` supports seeded construction, `update(const void *, size_t)`, and `finish()`.

## Control Flow
- Seeded construction runs an extra mix round before deriving buffer/pad/extra keys.
- `update` incorporates size, handles inputs larger than 16 bytes by tail-first plus 16-byte chunks, and handles small inputs through specialized reads.
- `finish` folds buffer and pad and rotates by low buffer bits.

## Dependencies
- Depends on stdint proxy, libc bit rotations/bit_cast, numeric limits, attributes/config, and `UInt128`.
- Uses compiler byte-order macros inside `read_little_endian`.

## Integration Points
- Suitable for libc containers or string routines that need deterministic portable hashing, not security.
- The constants match aHash-derived tested randomness values.

## Risks
- Not cryptographically secure; using it for adversarial hash tables would need separate collision-hardening analysis.
- Input reads copy through a stack buffer, so compiler optimization quality matters on hot paths.

## Test/Build Signals
- Tests should compare known outputs across little-endian and big-endian builds.
- SMHasher-style avalanche/collision suites and empty/small/boundary length tests are useful regression signals.
