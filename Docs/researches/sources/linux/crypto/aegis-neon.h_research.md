# Research: sources/linux/crypto/aegis-neon.h

## Purpose
This header defines the low-level NEON entry points for the AEGIS-128 SIMD implementation. It is the narrow interface between the architecture-gated wrapper code and the NEON/AES round implementation in `aegis128-neon-inner.c`.

## Important APIs / Data Structures
- `crypto_aegis128_init_neon()`
- `crypto_aegis128_update_neon()`
- `crypto_aegis128_encrypt_chunk_neon()`
- `crypto_aegis128_decrypt_chunk_neon()`
- `crypto_aegis128_final_neon()`

## Control Flow
- There is no executable control flow in this header; it exists purely to publish function signatures.
- Callers in `aegis128-neon.c` use these declarations to dispatch inside `scoped_ksimd()` regions.
- The inner implementation consumes opaque `void *state`/buffer pointers, keeping the wrapper independent of the exact vector-state struct layout.

## Dependencies
- Included by `aegis128-neon.c` and `aegis128-neon-inner.c`.
- Sits alongside `aegis.h`, which defines the higher-level AEGIS state contract used by algorithm code.

## Integration Points
- `aegis128-neon.c` uses these declarations to implement the public SIMD hooks exported to `aegis128-core.c`.
- `aegis128-neon-inner.c` provides the actual definitions.
- The opaque signatures reduce coupling to vector-specific types outside the NEON implementation file.

## Risks
- Because the interface uses `void *`, type mismatches are not caught by the compiler beyond pointer compatibility.
- Header drift between these declarations and the inner implementation would break the SIMD path at compile time.
- The interface assumes callers already established the correct SIMD context and architecture gating.

## Test / Build Signals
- This header is only meaningful in builds that include `aegis128-neon.c` and `aegis128-neon-inner.c`.
- Its presence in the AEGIS build split is a strong signal that SIMD support is intentionally isolated from the generic AEAD logic.
