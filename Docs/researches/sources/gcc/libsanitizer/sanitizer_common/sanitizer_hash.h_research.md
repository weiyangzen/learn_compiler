# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_hash.h

## Purpose
This header provides small incremental Murmur2-style hash builders for sanitizer internal data structures.

## Important APIs/Data Structures
- `class MurMur2HashBuilder` for 32-bit hashes
- `class MurMur2Hash64Builder` for 64-bit hashes
- Shared API shape: constructor with seed material, `add(...)`, `get()`

## Control Flow
- Construction seeds the hash state from a fixed constant mixed with the caller-supplied initializer
- `add` performs the Murmur2 mixing step for each appended integer
- `get` finalizes the internal state with the standard xor/multiply avalanche passes

## Dependencies
- `sanitizer_internal_defs.h` for `u32` and `u64`

## Integration Points
The builders are lightweight and header-only, making them suitable for stack depot keys, metadata fingerprints, or other runtime maps that need deterministic hashing without bringing in heavier utility code.

## Risks
- This is a simple non-cryptographic hash; it is only appropriate for internal bucketing, not adversarial input.
- The API hashes already-decoded integers, not byte streams, so callers must provide a stable serialization strategy.

## Test/Build Signals
- Header-only implementation makes inlining likely in optimized builds.
- The fixed constants and finalize steps are explicit, so regressions would come from source edits rather than external dependencies.
