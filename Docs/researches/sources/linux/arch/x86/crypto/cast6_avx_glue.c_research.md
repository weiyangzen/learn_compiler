# Research: sources/linux/arch/x86/crypto/cast6_avx_glue.c

## Purpose
This file connects the AVX CAST6 assembly implementation to the Linux skcipher API, exposing optimized ECB and CBC modes while retaining scalar fallbacks for non-vectorizable tails and CBC encryption.

## Important APIs and Data Structures
- `struct skcipher_alg cast6_algs[]` defines `ecb(cast6)` and `cbc(cast6)` registrations.
- `cast6_setkey_skcipher()` delegates to `cast6_setkey`.
- AVX entry points: `cast6_ecb_enc_8way`, `cast6_ecb_dec_8way`, `cast6_cbc_dec_8way`.
- Scalar fallbacks: `__cast6_encrypt` and `__cast6_decrypt`.
- Walker macros from `ecb_cbc_helpers.h` abstract scatterlist traversal and FPU section boundaries.

## Control Flow
- `cast6_init()` verifies SSE and YMM xstate support and registers the algorithm table.
- ECB paths walk request data, use the 8-way AVX helpers for full groups, and finish leftovers one block at a time.
- CBC encrypt stays serial and scalar because each plaintext block depends on the previous ciphertext.
- CBC decrypt uses the 8-way AVX routine for bulk ciphertext and scalar decrypt for the remainder.

## Dependencies
- Generic CAST6 implementation from `crypto/cast6.h`.
- Linux crypto skcipher registration and walking logic.
- The local helper macro layer in `ecb_cbc_helpers.h`.

## Integration Points
- Driver names are `ecb-cast6-avx` and `cbc-cast6-avx`.
- Shares the standard `struct cast6_ctx` with the generic CAST6 key schedule.
- Depends on the companion assembly file to implement all AVX entry points.

## Risks
- Runtime gating is strict; missing OS YMM support prevents module load even if the CPU advertises AVX.
- CBC encrypt is intentionally not accelerated, which can surprise consumers comparing encrypt and decrypt throughput.
- Any bug in the shared walk helpers would affect both CAST5 and CAST6 AVX wrappers.

## Test/Build Signals
- Successful build requires the CAST6 generic core and the AVX assembly object.
- Useful runtime tests include mode self-tests, misaligned scatterlist walks, and tail sizes below and above 8 blocks.
- Module load messages explicitly identify missing xfeatures when registration is skipped.
