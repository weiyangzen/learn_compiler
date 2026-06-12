# Research: sources/linux/crypto/aegis128-core.c

## Purpose
This file implements the AEAD-facing AEGIS-128 algorithm. It contains the generic software state machine, the request-time choice between generic and SIMD backends, associated-data handling, chunked encrypt/decrypt processing, tag generation/verification, and module registration of generic and SIMD variants.

## Important APIs / Data Structures
- `struct aegis_state` stores the five AEGIS state blocks.
- `struct aegis_ctx` stores the 16-byte key.
- `crypto_aegis128_setkey()` and `crypto_aegis128_setauthsize()` validate transform parameters.
- `crypto_aegis128_encrypt_generic()` / `crypto_aegis128_decrypt_generic()` implement the software path.
- `crypto_aegis128_encrypt_simd()` / `crypto_aegis128_decrypt_simd()` wrap the SIMD backend when available.
- Internal helpers include:
  - `crypto_aegis128_init()`
  - `crypto_aegis128_update_*()`
  - `crypto_aegis128_process_ad()`
  - `crypto_aegis128_process_crypt()`
  - `crypto_aegis128_final()`
- Two `struct aead_alg` instances are registered: `aegis128-generic` and optional higher-priority `aegis128-simd`.

## Control Flow
- Module init always registers the generic AEAD implementation. If SIMD support is compiled in and `crypto_aegis128_have_simd()` succeeds, it also registers a higher-priority SIMD variant and enables a static branch.
- For each request, the selected encrypt/decrypt function initializes a `skcipher_walk`, seeds the AEGIS state from key and IV, absorbs associated data, processes the plaintext/ciphertext stream, and finalizes the tag.
- Generic chunk processing computes the keystream/authentication mix from the state, XORs with input, updates the state with the plaintext form, and handles partial trailing blocks by zero-padding.
- Associated data is absorbed through `scatter_walk`, with a temporary block for non-block-aligned tails.
- Decrypt verifies the computed tag against the received tag. On failure it reruns the walk with `crypto_aegis128_wipe_chunk()` to zero the produced plaintext before returning `-EBADMSG`.
- SIMD dispatch is per-request: `aegis128_do_simd()` requires both compiled SIMD support and runtime `crypto_simd_usable()`.

## Dependencies
- Uses the AEAD frontend from `aead.c` via `crypto_register_aead()`.
- Depends on `aegis.h` for block helpers and on optional SIMD hooks from `aegis128-neon.c`.
- Uses `skcipher_walk` and `scatterwalk` to traverse request data.
- Uses jump labels/static keys and architecture SIMD helpers.

## Integration Points
- Exposes algorithm names `aegis128`, `aegis128-generic`, and `aegis128-simd`.
- Integrates with the generic crypto registry as a concrete AEAD provider.
- Relies on `aegis128-neon.c` and `aegis128-neon-inner.c` for the accelerated backend when enabled.
- Decryption failure handling is aligned with the AEGIS specification requirement not to release invalid plaintext.

## Risks
- Correctness depends on updating the state with plaintext rather than ciphertext in the right places; encrypt and decrypt paths differ subtly.
- Partial-block handling and associated-data tail absorption are easy places for authentication mismatches.
- The plaintext-wiping failure path is security-critical; regressions would leak unauthenticated data.
- Runtime SIMD gating mixes compile-time feature checks, static branching, and per-request usability checks, which can be tricky under preemption or unusual CPU states.

## Test / Build Signals
- Built under `CONFIG_CRYPTO_AEGIS128`; optional SIMD registration depends on `CONFIG_CRYPTO_AEGIS128_SIMD`.
- Registers via `module_init()`/`module_exit()` and exposes multiple crypto aliases.
- Distinct generic and SIMD priorities are a strong signal for comparative correctness/performance testing.
- The use of `skcipher_walk_aead_*()` and tag wiping on failure indicates both data-path and negative-authentication tests are important.
