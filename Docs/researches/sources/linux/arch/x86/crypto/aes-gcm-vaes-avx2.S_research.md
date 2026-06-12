# Research: sources/linux/arch/x86/crypto/aes-gcm-vaes-avx2.S

## Purpose
This file implements the VAES+VPCLMULQDQ+AVX2 AES-GCM fast path for x86_64. It covers three phases of GCM processing: key precomputation, GHASH updates for AAD, and combined CTR-mode encryption/decryption with GHASH accumulation, followed by tag finalization. Compared with the AVX512 sibling, it targets CPUs that have VAES without full AVX512 support and compensates for the smaller register file with a two-lane design and Karatsuba-based GHASH in the 4-vector path.

## Important APIs/Data Structures
- Exported entry points:
  - `aes_gcm_precompute_vaes_avx2`
  - `aes_gcm_aad_update_vaes_avx2`
  - `aes_gcm_enc_update_vaes_avx2`
  - `aes_gcm_dec_update_vaes_avx2`
  - `aes_gcm_enc_final_vaes_avx2`
  - `aes_gcm_dec_final_vaes_avx2`
- Key layout assumptions are encoded as offsets into `struct aes_gcm_key_vaes_avx2`:
  - AES key length at offset 0
  - AES round keys at offset 16
  - `h_powers` at offset 288
  - `h_powers_xored` immediately after the powers array
- Constant tables in `.rodata` drive partial-block handling and GHASH math:
  - byte-reflection masks
  - right-shift/byte-swap masks for partial tails
  - GHASH reduction polynomial constants
  - counter increment patterns
- Core macros:
  - `_ghash_mul_step`, `_ghash_mul`, `_ghash_mul_noreduce`, `_ghash_reduce`, `_ghash_square`
  - `_ghash_step_4x`, `_ghash_4x`
  - `_load_partial_block`, `_store_partial_block`
  - `_aes_gcm_update`, `_aes_gcm_final`

## Control Flow
`aes_gcm_precompute_vaes_avx2` encrypts the all-zero block with the expanded AES key to derive `H`, byte-reflects it, multiplies it by `x^-1` in the implementation’s GHASH representation, then derives `H^8..H^1`. It also stores XORed halves of selected powers in the order needed by Karatsuba multiplication.

`aes_gcm_aad_update_vaes_avx2` starts from the GHASH accumulator in memory and chooses among three paths: a fast last-block path for `<=16` bytes, a vectorized 4x loop for `>=128` bytes, and intermediate handling for one vector or a 17..31 byte tail. The function keeps the accumulator reduced to one XMM lane on exit.

`aes_gcm_enc_update_vaes_avx2` and `aes_gcm_dec_update_vaes_avx2` are generated from the same macro. Both load the current little-endian counter, GHASH accumulator, and AES round-key endpoints. Large inputs run through a 128-byte loop that interleaves CTR keystream generation with GHASH over ciphertext. Encryption hashes just-produced ciphertext; decryption hashes source ciphertext directly. Remaining bytes below 128 are handled by a tail path that accumulates unreduced GHASH products across the remaining 1..7 blocks, including careful partial-block logic for 1..16 and 17..31 byte tails, and reduces once at the end.

Finalization XORs the lengths block into the accumulator, multiplies by `H^1`, encrypts counter block 1, and folds the result into the authentication tag. Encryption stores the 16-byte computed tag back through `ghash_acc`. Decryption XORs the received tag into the compare path and uses `vptest` with a length mask so only the requested `taglen` bytes participate.

## Dependencies
- Requires `linux/linkage.h` for symbol macros.
- Assumes VAES, VPCLMULQDQ, and AVX2 availability from higher-level CPU dispatch.
- Relies on the key layout established in `aesni-intel_glue.c`; the hard-coded offsets must match the C struct exactly.
- Uses GCM-specific conventions from callers:
  - `le_ctr` is maintained externally between update calls
  - non-final segments must be block aligned
  - GHASH accumulator memory is caller-owned state

## Integration Points
- `aesni-intel_glue.c` selects this implementation when `FLAG_VAES_AVX2` is active and SIMD is usable.
- `gcm_setkey()` in the glue code prepares the expanded AES key, then calls `aes_gcm_precompute_vaes_avx2`.
- `gcm_process_assoc()` feeds AAD segments into `aes_gcm_aad_update_vaes_avx2`.
- `gcm_crypt()` uses the update entry points for payload processing and the final entry points for tag generation or verification.
- The reportable contract with C is narrow but strict: pointer arguments, counter semantics, tag-length semantics, and the exact in-memory key layout.

## Risks
- The assembly is layout-sensitive. Offset drift in `struct aes_gcm_key_vaes_avx2` would silently corrupt GHASH powers or AES round-key access.
- Counter updates only affect the low 32-bit word internally, matching GCM, so external callers must enforce correct counter management across calls.
- Partial-block logic uses overlapping loads/stores and custom shuffle tables; these paths are correctness-sensitive and easy to break in refactors.
- Karatsuba-specific `h_powers_xored` ordering is non-obvious; mismatched generation in C fallback or future maintenance would produce invalid tags.
- The code depends on callers respecting the “non-final updates are 16-byte aligned” rule. Violating that contract would break GHASH state.

## Test/Build Signals
- Build-time signal: the corresponding C glue file contains `static_assert()` checks for the offsets used here, especially `len`, `rndkeys`, `h_powers`, and `h_powers_xored`.
- Feature-gating signal: registration only occurs on systems with AVX2, VAES, VPCLMULQDQ, and compatible xstate support.
- Behavioral signals to watch:
  - tag verification failures on non-block-aligned last segments
  - regressions specific to 17..31 byte tails
  - mismatches between SIMD and no-SIMD GCM setkey fallback
  - failures only on VAES+AVX2 systems, not on AES-NI or AVX512 systems
