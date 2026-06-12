# Research: sources/linux/arch/x86/crypto/cast6-avx-x86_64-asm_64.S

## Purpose
This assembly file implements the x86_64 AVX fast path for CAST6, processing eight 128-bit blocks in parallel for ECB encrypt/decrypt and CBC decrypt.

## Important APIs and Data Structures
- Exported entry points: `cast6_ecb_enc_8way`, `cast6_ecb_dec_8way`, `cast6_cbc_dec_8way`.
- Internal workers: `__cast6_enc_blk8` and `__cast6_dec_blk8`.
- Round macros: `F1_2`, `F2_2`, `F3_2`, `Q`, and `QBAR`.
- Context layout assumptions:
  - `km` at offset `0` for masking subkeys.
  - `kr` at offset `12*4*4` for rotation subkeys.
- Shared AVX load/store helpers come from `glue_helper-asm-avx.S`.

## Control Flow
- Wrapper entry points load eight source blocks with `load_8way`, call the internal encrypt/decrypt worker, then store results with `store_8way` or `store_cbc_8way`.
- `__cast6_enc_blk8` and `__cast6_dec_blk8` byte-swap and transpose block lanes into a parallel form, preload rotation-key vectors, then execute the CAST6 round schedule through ordered `Q`/`QBAR` macro expansions.
- CBC decrypt finishes by XORing decrypted blocks with the previous ciphertext stream via `store_cbc_8way`, preserving CBC chaining semantics.

## Dependencies
- External S-box tables `cast_s1` through `cast_s4`.
- AVX register operations plus kernel frame/linkage macros.
- Local helper macros from `glue_helper-asm-avx.S`.

## Integration Points
- Called by `cast6_avx_glue.c` as the bulk implementation for skcipher ECB/CBC decrypt.
- Consumes `struct cast6_ctx` memory laid out exactly as expected by the `km` and `kr` offsets.
- Expects higher-level glue to gate use behind xfeature checks and FPU context handling.

## Risks
- The implementation is tightly coupled to the CAST6 key layout; any context layout drift would silently corrupt rounds.
- CBC decrypt correctness depends on the helper macro using the original ciphertext ordering precisely.
- Hand-written register usage is dense and nontrivial to audit; maintenance risk is high relative to C code.

## Test/Build Signals
- Build success requires the file to assemble against x86_64 AVX-capable kernel configs and link against CAST S-box symbols.
- Functional testing should cover 8-block-aligned and tail cases, plus in-place CBC decrypt.
- Performance-sensitive regressions would show up in ECB/CBC decrypt benchmarks compared with scalar CAST6.
