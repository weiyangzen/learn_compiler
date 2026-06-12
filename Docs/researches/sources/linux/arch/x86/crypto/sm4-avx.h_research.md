# Research: sources/linux/arch/x86/crypto/sm4-avx.h

## Purpose
This header defines the shared C-side helper interface for the SM4 AES-NI/AVX and AVX2 glue modules, especially the reusable ECB/CBC/CTR request handlers.

## Important APIs and Data Structures
- `typedef void (*sm4_crypt_func)(const u32 *rk, u8 *dst, const u8 *src, u8 *iv);`
- Helper declarations:
  - `sm4_avx_ecb_encrypt`
  - `sm4_avx_ecb_decrypt`
  - `sm4_cbc_encrypt`
  - `sm4_avx_cbc_decrypt`
  - `sm4_avx_ctr_crypt`
- Includes `crypto/sm4.h` for `struct sm4_ctx`.

## Control Flow
- No runtime logic exists in the header.
- It defines the contract that mode-specific glue passes a block-size threshold and low-level assembly callback into shared helper functions.

## Dependencies
- Linux type definitions and generic SM4 context declarations.
- Implementations provided by `sm4_aesni_avx_glue.c`.

## Integration Points
- Included by both `sm4_aesni_avx_glue.c` and `sm4_aesni_avx2_glue.c`.
- Allows AVX2 glue to reuse the AVX C walkers while swapping in wider assembly callbacks.

## Risks
- The `sm4_crypt_func` signature is mode-specific; misuse across ECB-like and chaining modes would be incorrect.
- Header/API drift would break both SM4 glue modules simultaneously.

## Test/Build Signals
- Main signal is clean compilation and linkage across both AVX-width glue modules.
- Functional validation is indirect through ECB/CBC/CTR mode tests in the consumers.
