# Research: sources/linux/arch/x86/crypto/serpent-avx2-asm_64.S

## Purpose
This assembly file implements a 16-way AVX2 Serpent engine for x86_64 and exposes ECB/CBC decrypt entry points that operate on sixteen 128-bit blocks in parallel.

## Important APIs and Data Structures
- Internal workers: `__serpent_enc_blk16`, `__serpent_dec_blk16`.
- Exported wrappers: `serpent_ecb_enc_16way`, `serpent_ecb_dec_16way`, `serpent_cbc_dec_16way`.
- Uses YMM-based S-box and inverse S-box macro families along with key macros `K2`, `LK2`, and `KL2`.
- Includes `glue_helper-asm-avx2.S` for 16-way load/store/CBC store helpers.
- Uses the same Serpent key schedule assumptions as the generic core.

## Control Flow
- Wrapper functions load sixteen blocks, call the internal 16-block worker, then store or CBC-postprocess the outputs.
- Internal encrypt/decrypt workers transpose blocks into a bit-sliced representation, run Serpent’s 32-round schedule through macro-expanded vector logic, then transpose back and byte-swap before return.
- CBC decrypt uses the AVX2 helper include to XOR with prior ciphertext blocks in packed 256-bit form.

## Dependencies
- AVX2 instruction set and x86_64 kernel assembler environment.
- Shared helper include `glue_helper-asm-avx2.S`.
- Generic Serpent key schedule layout from `crypto/serpent.h`.

## Integration Points
- Consumed directly by `serpent_avx2_glue.c`.
- Coexists with the 8-way AVX implementation, which the glue layer uses as a fallback for leftover full-width chunks smaller than 16 blocks.

## Risks
- Packed 16-way CBC chaining is sensitive to exact lane ordering.
- The file duplicates much of the AVX logic at a wider width; keeping behavior aligned across both variants is a maintenance burden.
- Requires correct AVX2 runtime gating from the C glue or execution would be unsafe.

## Test/Build Signals
- Build success requires AVX2-capable assembler support and correct symbol linkage.
- Tests should cover 16-block aligned inputs, mixed 16+8+tail workloads, and equivalence with scalar Serpent outputs.
- Benchmarks should confirm the AVX2 path is preferred where available and that fallback to AVX remains correct.
