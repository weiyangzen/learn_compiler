# Research: sources/linux/arch/x86/crypto/sm4_aesni_avx_glue.c

## Purpose
This file is both a standalone AVX/AES-NI SM4 skcipher driver and the shared C helper implementation reused by the AVX2 SM4 wrapper. It owns the request-walking logic for ECB, CBC encrypt/decrypt, and CTR.

## Important APIs and Data Structures
- Shared exported helpers:
  - `sm4_avx_ecb_encrypt`
  - `sm4_avx_ecb_decrypt`
  - `sm4_cbc_encrypt`
  - `sm4_avx_cbc_decrypt`
  - `sm4_avx_ctr_crypt`
- Local worker `ecb_do_crypt()` batches through `sm4_aesni_avx_crypt8` and `sm4_aesni_avx_crypt4`.
- Assembly callbacks:
  - `sm4_aesni_avx_crypt4`
  - `sm4_aesni_avx_crypt8`
  - `sm4_aesni_avx_ctr_enc_blk8`
  - `sm4_aesni_avx_cbc_dec_blk8`
- Registered algorithm table includes ECB, CBC, and CTR skciphers at priority 400.

## Control Flow
- Init requires AVX, AES, OSXSAVE, and YMM xstate support.
- `ecb_do_crypt()` walks the request, enters kernel FPU mode, processes 8-block chunks first, then 1..4 block chunks, then completes the walk.
- `sm4_cbc_encrypt()` is purely scalar and serial: XOR with IV, encrypt one block, update IV.
- `sm4_avx_cbc_decrypt()` uses the passed-in bulk callback for large batches, then decrypts smaller tails by generating keystream-like temporary buffers with `sm4_aesni_avx_crypt8` and applying XOR in reverse-safe order.
- `sm4_avx_ctr_crypt()` uses the bulk callback for large groups, then handles remaining full blocks in software-generated counter batches, and finally processes a partial tail with a single scalar block.

## Dependencies
- Generic SM4 key schedule and scalar `sm4_crypt_block`.
- `kernel_fpu_begin/end`, `skcipher_walk_virt`, `crypto_inc`, and `crypto_xor_cpy`.
- Interface contract defined in `sm4-avx.h`.

## Integration Points
- Registers driver names `ecb-sm4-aesni-avx`, `cbc-sm4-aesni-avx`, and `ctr-sm4-aesni-avx`.
- Exports helper functions so `sm4_aesni_avx2_glue.c` can reuse the walker logic.
- Mode-specific AVX2 code plugs into this file via function pointers and bulk-size arguments.

## Risks
- This file has the most complex C-side control flow in the subset, especially CBC decrypt and CTR tail handling.
- Tail logic uses temporary buffers and reverse traversal, which is easy to break for in-place operation or off-by-one cases.
- Helper/export reuse means a change here can affect both AVX and AVX2 SM4 drivers.

## Test/Build Signals
- Build should confirm exported helper symbols are available to the AVX2 module.
- Tests should cover partial final blocks in CTR, in-place CBC decrypt, and request sizes that mix bulk and tail loops.
- Performance checks should confirm 8-block batching is actually used on larger requests.
