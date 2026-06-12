# Research: sources/linux/arch/x86/crypto/aes-xts-avx-x86_64.S

## Purpose
This file implements modern x86_64 AES-XTS primitives for three CPU classes from one macro-based source: AES-NI+AVX, VAES+AVX2, and VAES+AVX512. It focuses on data-path encryption/decryption and tweak evolution, including ciphertext stealing for non-block-multiple lengths, and is structured to generate several concrete entry points with minimal duplicated logic.

## Important APIs/Data Structures
- Exported entry points:
  - `aes_xts_encrypt_iv`
  - `aes_xts_encrypt_aesni_avx`
  - `aes_xts_decrypt_aesni_avx`
  - `aes_xts_encrypt_vaes_avx2`
  - `aes_xts_decrypt_vaes_avx2`
  - `aes_xts_encrypt_vaes_avx512`
  - `aes_xts_decrypt_vaes_avx512`
- Input contract for the generated XTS functions:
  - AES data key context in `struct crypto_aes_ctx`
  - source pointer, destination pointer, byte length
  - mutable 16-byte tweak buffer containing the next tweak, not the raw IV
- Important macro families:
  - register abstraction and vector-length adaptation: `_define_Vi`, `_define_aliases`, `_vmovdqu`, `_vbroadcast128`, `_vpxor`
  - tweak math: `_next_tweak`, `_next_tweakvec`, `_compute_first_set_of_tweaks`, `_tweak_step_mulx`, `_tweak_step_pclmul`, `_tweak_step`
  - round-key setup and AES helpers: `_setup_round_keys`, `_vaes`, `_vaeslast`, `_vaes_1x`, `_vaes_4x`, `_aes_crypt`
  - top-level generator: `_aes_xts_crypt`
- Constant tables support GF(2^128) tweak multiplication and ciphertext-stealing shuffles.

## Control Flow
`aes_xts_encrypt_iv` is a small helper that AES-encrypts the on-wire IV with the tweak key to produce the first tweak. The glue code uses it before calling a data-path function.

Each generated `aes_xts_{en,de}crypt_*` function begins by loading the AES key length, rebasing the round-key pointer, optionally caching round keys, and constructing the first four tweak vectors. The main loop then processes `4 * VL` bytes at a time. For each vector batch, source blocks are XORed with the current tweaks and round-0 key, encrypted or decrypted through the selected AES rounds, and XORed with the tweaks again on the last round. While those rounds run, `_tweak_step` computes the next set of four tweak vectors in parallel.

When the total length is not large enough for the batched path, the function falls back to one-vector-at-a-time processing for `VL > 16`, then one-block-at-a-time processing for any remaining full blocks. If `LEN` ends with a partial block, the function performs XTS ciphertext stealing. Encryption reuses the already-produced ciphertext of the previous full block as the CTS intermediate; decryption delays the last full block so the final two tweaks can be applied in reverse order.

The function always writes back the next tweak to memory on normal block-aligned completion, which allows continuation calls across scatterlist segments.

## Dependencies
- Includes `linux/linkage.h` and `linux/cfi_types.h`.
- Depends on the standard `crypto_aes_ctx` layout, especially the key length at offset 480 and the round-key arrangement shared with the older AES-NI assembly.
- Assumes runtime CPU dispatch is performed in C:
  - AES-NI+AVX path for legacy vector width
  - VAES+AVX2 path for 256-bit vectors
  - VAES+AVX512 path for 512-bit vectors and 32-register caching
- Uses VPCLMULQDQ-based tweak vector generation on VAES variants to avoid tweak-generation bottlenecks.

## Integration Points
- `aesni-intel_glue.c` exposes these symbols through `xts_crypt()` and the `DEFINE_AVX_SKCIPHER_ALGS` macro family.
- `xts_setkey_aesni()` prepares the tweak and data keys in C; this assembly only consumes the expanded data-key context and current tweak.
- `xts_crypt()` uses `aes_xts_encrypt_iv` first, then dispatches to one of these data-path functions depending on CPU capability and algorithm registration priority.
- The ciphertext-stealing behavior here is relied on by the C slowpath, which arranges that the last full block and partial block arrive in one call.

## Risks
- The generated code serves three different vector configurations from one source; incorrect macro edits can easily fix one variant while breaking another.
- The round-key rebasing logic depends on the `crypto_aes_ctx` key schedule layout and on the decryption keys being stored 240 bytes after the encryption keys in the classic AES-NI context.
- CTS handling is subtle, especially the decryption path where the last full block is excluded from the main loop and reprocessed with reversed tweak order.
- The AVX512 variant caches many round keys in registers; register-pressure changes can have correctness or ABI implications if not kept aligned with the macro design.
- Continuation semantics rely on the final tweak being stored back only after the right number of blocks have been consumed.

## Test/Build Signals
- Build signal: this file instantiates six concrete symbols by rebinding `VL` and `USE_AVX512`; assembler failures often indicate a macro path was broken.
- Runtime signal: algorithm registration priorities in the glue code determine which concrete symbol is selected on a given CPU.
- Useful validation cases:
  - 512-byte and 4096-byte sector sizes, the main optimization targets
  - lengths of `16 + n` where `1 <= n <= 15` to exercise CTS
  - in-place encryption/decryption, because the CTS paths are careful about load/store ordering
  - cross-variant comparison among AESNI-AVX, VAES-AVX2, and VAES-AVX512 outputs
