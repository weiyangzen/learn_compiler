# Research: sources/linux/arch/x86/crypto/aria_aesni_avx2_glue.c

## Purpose
This glue module exposes the AVX2 ARIA assembly backend to the Linux skcipher API. It registers ECB and CTR algorithms, handles runtime feature detection, and falls back across 32-way, 16-way, and scalar code paths depending on request size and hardware capabilities.

## Important APIs/Data Structures
- Exported assembly hooks: `aria_aesni_avx2_encrypt_32way`, `aria_aesni_avx2_decrypt_32way`, `aria_aesni_avx2_ctr_crypt_32way`, plus GFNI variants.
- `static struct aria_avx_ops aria_ops` stores the runtime-selected 16-way and 32-way callbacks.
- `struct aria_avx2_request_ctx` contains a 32-way keystream buffer sized by `ARIA_AESNI_AVX2_PARALLEL_BLOCK_SIZE`.
- Registered algorithms: `ecb(aria)` with driver `ecb-aria-avx2`, and `ctr(aria)` with driver `ctr-aria-avx2`.

## Control Flow
- Module init verifies `AVX`, `AVX2`, `AES`, and `OSXSAVE`, validates XSTATE support for YMM registers, and chooses either GFNI or non-GFNI 16-way/32-way backends.
- ECB handlers use the helper macros to walk the request, preferring 32-way blocks, then 16-way blocks, then scalar `aria_encrypt` / `aria_decrypt`.
- CTR mode walks the request manually, using `kernel_fpu_begin()` around 32-way and 16-way vector calls, scalar encryption for single blocks, and a final partial-block path only when processing the last walk segment.
- `aria_avx2_init_tfm` enlarges request context storage so CTR can hold a full 32-way keystream buffer.

## Dependencies
- Includes `crypto/aria.h`, `ecb_cbc_helpers.h`, and `aria-avx.h`.
- Depends on scalar ARIA helpers such as `aria_set_key`, `aria_encrypt`, `aria_decrypt`, `crypto_inc`, and `crypto_xor_cpy`.
- Depends on the lower-width AVX assembly object as a fallback when this module is built without GFNI.

## Integration Points
- Registers with the kernel crypto API via `crypto_register_skciphers`.
- Uses `struct aria_ctx` from the generic ARIA implementation for key schedules and context storage.
- Reuses 16-way callbacks declared in the shared ARIA header, so this module is coupled to both the AVX and AVX2 objects.

## Risks
- `ecb_do_encrypt` and `ecb_do_decrypt` still advertise a `rkey` parameter but the actual work is delegated through helper macros; future refactors could misunderstand that contract.
- CTR mode correctness depends on the vector and scalar paths updating `walk.iv` identically.
- The partial-block branch is intentionally restricted to the final walk segment; misuse of the walk helpers could expose leftover data handling bugs.
- Request size for CTR is large, so callers and algorithm flags must stay aligned.

## Test/Build Signals
- The driver priority is `500`, signaling this module is intended to outrank the AVX implementation when available.
- The `CRYPTO_ALG_SKCIPHER_REQSIZE_LARGE` flag on CTR confirms the oversized request context is expected by the crypto API.
- Successful build requires both AVX2-local symbols and shared 16-way ARIA symbols to resolve.
