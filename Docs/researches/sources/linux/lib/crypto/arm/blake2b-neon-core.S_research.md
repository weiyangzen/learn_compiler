# Research: sources/linux/lib/crypto/arm/blake2b-neon-core.S

## Purpose
This ARM NEON assembly file implements the BLAKE2b compression function. It accelerates 64-bit BLAKE2b mixing on ARM processors with NEON.

## Important APIs/data structures
The exported function is `blake2b_compress_neon(struct blake2b_ctx *ctx, const u8 *data, size_t nblocks, u32 inc)`. It uses the first fields of `struct blake2b_ctx`: `h[8]`, `t[2]`, and `f[2]`. Local tables include rotation byte indices for 24-bit and 16-bit rotates and the BLAKE2b initialization vector.

## Control flow
The function saves registers, allocates a 32-byte aligned stack spill area, loads the chaining value, then loops over message blocks. Each block increments the counter, loads IV, counter, flags, and all 16 message words into NEON registers, executes 12 BLAKE2b rounds via `_blake2b_round`, folds `v[0..15]` back into `h[0..7]`, and advances to the next block.

## Dependencies
It depends on NEON support, `linux/linkage.h`, ARM assembler syntax, and the generic BLAKE2b context layout. The C wrapper is responsible for checking SIMD availability and entering kernel SIMD scope.

## Integration points
`arm/blake2b.h` declares and dispatches to this function when `CRYPTO_LIB_BLAKE2B_ARCH` is enabled and NEON is available.

## Risks
The code assumes the context field order described in comments. Counter overflow handling is present, but changes to `inc` semantics could break it. NEON register usage requires correct kernel SIMD bracketing by the caller.

## Test/build signals
Build requires ARM NEON assembler support. Runtime validation should compare BLAKE2b digests against generic compression for single and multiple blocks, final-block flags, counter overflow edges, and large inputs split by the C wrapper.
