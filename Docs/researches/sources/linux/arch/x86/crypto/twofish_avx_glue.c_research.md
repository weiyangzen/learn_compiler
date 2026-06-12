# Research: sources/linux/arch/x86/crypto/twofish_avx_glue.c

## Purpose
This module registers the AVX Twofish skcipher drivers and orchestrates a three-tier execution strategy: 8-way AVX first, then 3-way integer parallelism, then scalar fallback.

## Important APIs and Data Structures
- `struct skcipher_alg twofish_algs[]` registers `ecb(twofish)` and `cbc(twofish)` at priority 400.
- Key setup uses `twofish_setkey`.
- AVX entry points: `twofish_ecb_enc_8way`, `twofish_ecb_dec_8way`, `twofish_cbc_dec_8way`.
- 3-way helpers from `twofish.h`: `__twofish_enc_blk_3way`, `twofish_dec_blk_3way`, `twofish_dec_blk_cbc_3way`.
- Scalar helpers: `twofish_enc_blk` and `twofish_dec_blk`.

## Control Flow
- Init checks SSE and YMM xstate support before registration.
- ECB encrypt/decrypt use 8-block AVX batches, then 3-block batches, then single-block cleanup.
- CBC encrypt is scalar and serial.
- CBC decrypt uses the same descending width order: 8-way AVX, 3-way CBC-safe helper, then scalar one-block decrypt.

## Dependencies
- `twofish.h` for scalar and 3-way declarations.
- Shared walker/FPU helpers from `ecb_cbc_helpers.h`.
- Generic Twofish key schedule and context layout.

## Integration Points
- Driver names are `ecb-twofish-avx` and `cbc-twofish-avx`.
- Reuses both AVX assembly and 3-way integer assembly in the same request path.
- Sits above the 3-way wrapper in priority, so it should win on supported systems.

## Risks
- Boundary handling between 8-way, 3-way, and scalar paths is a likely source of subtle bugs.
- CBC decrypt correctness depends on the 3-way helper preserving ciphertext when buffers alias.
- CBC encrypt remains scalar, so only part of the mode matrix benefits from AVX.

## Test/Build Signals
- Build requires successful linkage of AVX, 3-way, and scalar Twofish symbols.
- Runtime tests should include request sizes that exercise all three path widths in one call.
