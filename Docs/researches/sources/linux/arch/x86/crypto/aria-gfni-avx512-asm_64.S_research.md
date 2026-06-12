# Research: sources/linux/arch/x86/crypto/aria-gfni-avx512-asm_64.S

## Purpose
This file provides the AVX512/GFNI backend for ARIA, processing 64 blocks in parallel for ECB-style operations and CTR keystream generation. It is the highest-width ARIA implementation in this subset and is intended to sit above the AVX and AVX2 variants as a runtime-selected fast path.

## Important APIs/Data Structures
- Public entry points: `aria_gfni_avx512_encrypt_64way`, `aria_gfni_avx512_decrypt_64way`, `aria_gfni_avx512_ctr_crypt_64way`.
- Internal helpers: `__aria_gfni_avx512_crypt_64way`, `__aria_gfni_avx512_ctr_gen_keystream_64way`.
- Uses the external ARIA context layout through generated offsets such as `ARIA_CTX_enc_key`, `ARIA_CTX_dec_key`, and `ARIA_CTX_rounds`.
- Important constant tables include byteswap masks and counter vectors such as `.Lcounter0123_lo`, `.Lcounter4444_lo`, and `.Lcounter1111_hi`.

## Control Flow
- Encrypt/decrypt wrappers load the correct key schedule, byteslice 64 input blocks into ZMM registers, invoke the shared round engine, and then unpack/store the results.
- `__aria_gfni_avx512_crypt_64way` runs the FO/FE round sequence and branches on the round count to finish the 128-, 192-, or 256-bit key schedule correctly.
- CTR mode constructs 64 sequential counters from a big-endian 128-bit IV, using a vector-add fast path when the low 64 bits will not wrap and an `add_le128` carry path when they will.
- After generating counters, CTR mode encrypts them with the encryption schedule and XORs the keystream with the source data.

## Dependencies
- Includes `linux/linkage.h`, `asm/frame.h`, `asm/asm-offsets.h`, and `linux/cfi_types.h`.
- Depends on AVX512F, AVX512VL, and GFNI support being verified by the C glue before control reaches these symbols.
- Relies on ARIA round-key layout and round-count conventions defined outside this file.

## Integration Points
- Called from `aria_gfni_avx512_glue.c`, which also wires in 16-way and 32-way GFNI fallbacks through `struct aria_avx_ops`.
- Symbol signatures must remain aligned with `aria-avx.h`.
- The CTR IV update semantics must match the scalar fallback used for leftover blocks in the glue code.

## Risks
- AVX512 register permutations and byteslice output order are fragile and hard to review.
- Counter generation uses mixed scalar and vector carry handling; a subtle off-by-one would break long CTR streams.
- Because the file only implements GFNI-backed S-box work, dispatching to it on unsupported hardware would fail catastrophically if feature checks regressed.

## Test/Build Signals
- Exported 64-way symbols are referenced directly by the AVX512 glue module.
- The presence of lower-width fallback integration in the glue code indicates this file is expected to coexist with the AVX and AVX2 ARIA objects, not replace them.
- Build-time dependence on generated ARIA offsets ensures context-layout drift is caught early.
