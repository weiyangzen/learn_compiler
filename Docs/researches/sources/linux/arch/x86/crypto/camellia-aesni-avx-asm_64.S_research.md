# Research: sources/linux/arch/x86/crypto/camellia-aesni-avx-asm_64.S

## Purpose
This file implements 16-way parallel Camellia ECB encryption/decryption and CBC decryption using AES-NI and AVX registers. It accelerates bulk Camellia processing by byteslicing 16 blocks and emulating Camellia's nonlinear layers with AES-assisted transforms.

## Important APIs/Data Structures
- Public symbols: `camellia_ecb_enc_16way`, `camellia_ecb_dec_16way`, `camellia_cbc_dec_16way`.
- Internal engines: `__camellia_enc_blk16`, `__camellia_dec_blk16`.
- Expects the `struct camellia_ctx` layout encoded by `key_table` and `key_length` offsets.
- Major macro groups: `enc_rounds16`, `dec_rounds16`, `fls16`, byteslice pack/unpack helpers, and affine-transform lookup tables for AES-based S-box isolation.

## Control Flow
- The ECB wrappers pack 16 input blocks, reuse the destination buffer as temporary storage, call the internal encrypt/decrypt engine, then unpack and store output in the register order expected by the wrapper.
- `__camellia_enc_blk16` executes Camellia round groups with FL/FLINV layers inserted after rounds 8 and 16, and optionally after round 24 for 192-/256-bit keys.
- `__camellia_dec_blk16` reverses that schedule, using the caller-provided `max` round offset derived from `key_length`.
- `camellia_cbc_dec_16way` decrypts into temporary stack storage when needed, then XORs each plaintext block with the previous ciphertext block to complete CBC chaining.

## Dependencies
- Includes `linux/linkage.h`, `linux/cfi_types.h`, and `asm/frame.h`.
- Depends on `struct camellia_ctx` and the key schedule populated by the C glue.
- Assumes callers provide FPU-safe context before invoking these XMM-heavy routines.

## Integration Points
- `camellia_aesni_avx_glue.c` exports and invokes the three public symbols.
- `camellia.h` declares the same entry points for use by glue and fallback layers.
- The code interoperates with scalar and 2-way Camellia routines for request tails handled outside this file.

## Risks
- The output ordering is intentionally permuted internally; wrappers must preserve the exact `write_output` order.
- CBC decrypt uses stack scratch space to survive `dst == src`; changing that assumption would break in-place operation.
- AES-NI-based S-box emulation is macro-dense and difficult to audit for correctness or portability.

## Test/Build Signals
- Public symbols are exported by the AVX glue module, confirming this file is part of the module ABI.
- The `key_length` branch structure mirrors Camellia's 128-bit versus 192/256-bit round schedule and is a useful correctness signal.
- Build success depends on consistency between this file's context offsets and `camellia.h` / `camellia_glue.c`.
