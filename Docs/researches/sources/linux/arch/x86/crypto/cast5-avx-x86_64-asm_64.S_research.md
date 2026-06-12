# Research: sources/linux/arch/x86/crypto/cast5-avx-x86_64-asm_64.S

## Purpose
This file implements 16-way parallel CAST5 processing using AVX/XMM registers. It provides bulk ECB encrypt/decrypt and CBC decrypt kernels intended for a higher-level glue layer outside this subset.

## Important APIs/Data Structures
- Public symbols: `cast5_ecb_enc_16way`, `cast5_ecb_dec_16way`, `cast5_cbc_dec_16way`.
- Internal helpers: `__cast5_enc_blk16`, `__cast5_dec_blk16`.
- Encoded context layout:
  - `km` for masking subkeys.
  - `kr` for rotation subkeys.
  - `rr` as the reduced-round indicator.
- Depends on external CAST S-box tables `cast_s1`, `cast_s2`, `cast_s3`, and `cast_s4`.

## Control Flow
- Input wrappers load 16 blocks into eight XMM registers, call the internal encrypt/decrypt helper, and store outputs in the post-Feistel left/right order expected by CAST5 block format.
- `__cast5_enc_blk16` byteswaps and packs blocks, preloads rotation material, runs 12 mandatory rounds, and conditionally executes rounds 13-16 only when the `rr` flag indicates the long-round variant.
- `__cast5_dec_blk16` performs the same reduced-round check in reverse order and uses a separate setup path for the reduced-round case.
- `cast5_cbc_dec_16way` decrypts 16 blocks and then XORs each plaintext block with the preceding ciphertext chain to produce CBC output.

## Dependencies
- Includes `linux/linkage.h` and `asm/frame.h`.
- Depends on the CAST5 context layout and S-box definitions from code not included in this subset.
- Assumes callers handle CPU feature gating and FPU state protection before entry.

## Integration Points
- Symbol names suggest a glue module analogous to the Camellia and ARIA layers, though that file is not part of this subset.
- The CBC decrypt entry point is specialized for mode glue that can present contiguous ciphertext blocks.

## Risks
- The meaning of the `rr` field is encoded only by convention here; if the higher-level key schedule changes reduced-round signaling, correctness breaks.
- The file is dense with macro-expanded lookup logic and register interleaving, making round-order bugs difficult to review.
- Because no companion glue file is in this subset, the public ABI must be inferred from symbol names rather than a local header declaration.

## Test/Build Signals
- The presence of standalone public symbols for ECB and CBC decrypt indicates this object is meant to be linked into a skcipher-facing module.
- External S-box references and context offsets are the main link-time contracts; unresolved symbols here would immediately expose ABI drift.
