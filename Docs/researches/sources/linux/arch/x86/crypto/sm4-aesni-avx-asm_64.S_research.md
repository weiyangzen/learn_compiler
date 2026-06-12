# Research: sources/linux/arch/x86/crypto/sm4-aesni-avx-asm_64.S

## Purpose
This file implements the x86_64 AES-NI/AVX acceleration for SM4, including 4-block and 8-block bulk transforms plus dedicated CTR and CBC decrypt kernels.

## Important APIs and Data Structures
- Exported symbols:
  - `sm4_aesni_avx_crypt4`
  - `sm4_aesni_avx_crypt8`
  - `sm4_aesni_avx_ctr_enc_blk8`
  - `sm4_aesni_avx_cbc_dec_blk8`
- Internal worker: `__sm4_crypt_blk8`.
- Uses byte-swap and nibble-mask tables in `.rodata`.
- The round macros are built around AES-NI-assisted transformations that emulate SM4’s non-linear layer.

## Control Flow
- `sm4_aesni_avx_crypt4` handles 1..4 blocks directly.
- `sm4_aesni_avx_crypt8` uses the 8-block worker for 5..8 blocks and falls back to `crypt4` for smaller counts.
- `sm4_aesni_avx_ctr_enc_blk8` builds eight successive counter blocks from the IV, handles carry-sensitive cases separately, encrypts them, XORs with plaintext, and stores the updated IV.
- `sm4_aesni_avx_cbc_dec_blk8` decrypts eight ciphertext blocks, XORs each with the previous ciphertext/IV chain, and writes back the next IV.

## Dependencies
- AES-NI, AVX, and x86_64 frame/linkage support.
- C glue must supply round-key arrays and preserve FPU state around entry.

## Integration Points
- Consumed by `sm4_aesni_avx_glue.c`.
- Implements the low-level kernels behind the generic helper APIs declared in `sm4-avx.h`.

## Risks
- CTR IV construction is subtle, especially around 64-bit overflow and big-endian counter handling.
- The implementation mixes partial-width handling (`crypt4`) with bulk-width handling (`crypt8`), so boundary errors around block counts are plausible.
- Correctness depends on the SM4 round-key order chosen by the caller for encrypt versus decrypt.

## Test/Build Signals
- Build requires AES-NI and AVX-capable assembly support.
- Good tests include 1..8 block ECB requests, CTR counter overflow edges, and CBC decrypt with in-place buffers.
