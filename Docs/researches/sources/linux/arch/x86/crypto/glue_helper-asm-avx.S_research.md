# Research: sources/linux/arch/x86/crypto/glue_helper-asm-avx.S

## Purpose
This file is a shared macro include for 128-bit block cipher AVX assembly implementations. It standardizes how eight 16-byte blocks are loaded, stored, and postprocessed for CBC decrypt.

## Important APIs and Data Structures
- `load_8way(src, ...)` loads eight 128-bit blocks into vector registers.
- `store_8way(dst, ...)` writes eight vector registers back to memory.
- `store_cbc_8way(src, dst, ...)` XORs the decrypted lanes against the previous ciphertext chain and stores them.
- The macros are include-time building blocks, not standalone callable functions.

## Control Flow
- `load_8way` is a straight-line sequence of `vmovdqu` loads from consecutive 16-byte offsets.
- `store_8way` performs the symmetric store sequence.
- `store_cbc_8way` applies CBC post-decrypt XORs using the previous ciphertext blocks, then delegates the final stores to `store_8way`.

## Dependencies
- Assumes AVX-capable assembler syntax and a caller-provided register convention.
- Intended for inclusion from cipher-specific assembly files such as CAST6, Serpent AVX, and Twofish AVX.

## Integration Points
- Included with `#include "glue_helper-asm-avx.S"` from parallel block cipher assembly modules.
- Encodes a common memory layout expectation: eight consecutive 16-byte blocks.
- CBC helper assumes the first block is already paired with the live IV register and the remaining blocks use ciphertext from `src`.

## Risks
- Because these are macros, register aliasing mistakes in including files can silently break behavior.
- The helper is specialized for 128-bit block ciphers and eight-way AVX packing; reusing it outside that contract would be incorrect.
- CBC chaining order is subtle and easy to misuse if the caller’s register ordering changes.

## Test/Build Signals
- Build validation is indirect: any consuming assembly file must still assemble and pass functional tests.
- Good runtime coverage comes from CBC decrypt vectors across eight-block boundaries and in-place decrypt scenarios.
- Performance regressions would usually appear in the consuming cipher modules rather than here directly.
