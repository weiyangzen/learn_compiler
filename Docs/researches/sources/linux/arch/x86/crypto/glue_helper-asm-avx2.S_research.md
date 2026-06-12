# Research: sources/linux/arch/x86/crypto/glue_helper-asm-avx2.S

## Purpose
This macro include is the AVX2/YMM analogue of the AVX helper file. It provides shared 16-way load/store and CBC post-decrypt operations for 128-bit block ciphers that pack two blocks per YMM lane group.

## Important APIs and Data Structures
- `load_16way(src, ...)` loads sixteen 16-byte blocks as eight 32-byte YMM vectors.
- `store_16way(dst, ...)` stores the YMM vectors back to memory.
- `store_cbc_16way(src, dst, ..., t0)` reconstructs CBC chaining across the packed representation and stores results.

## Control Flow
- `load_16way` and `store_16way` are linear `vmovdqu` sequences at 32-byte strides.
- `store_cbc_16way` reconstructs the missing previous-ciphertext relationship for the first lane with `vinserti128`, XORs each vector against the appropriate ciphertext bytes, then performs the final stores.

## Dependencies
- AVX2 vector instructions and a caller-managed register convention.
- Used as an include file, not linked independently.

## Integration Points
- Included from AVX2 cipher assembly modules such as the 16-way Serpent implementation.
- Assumes sixteen consecutive 16-byte ciphertext blocks packed into eight YMM registers.
- Provides the CBC-specific data movement that higher-level glue code relies on for decrypt-mode acceleration.

## Risks
- The packed CBC XOR logic is denser than the AVX version and depends on exact block ordering within 256-bit registers.
- Callers must provide a scratch temporary register `t0`; aliasing it incorrectly can corrupt output.
- Any future change to packing format in a consumer requires synchronized changes here.

## Test/Build Signals
- Assembly consumers must still compile and link after macro expansion.
- Functional coverage should stress 16-block CBC decrypt, especially the first and last blocks where chaining and IV update are easiest to break.
- Performance-sensitive tests should confirm no accidental fallback to smaller-width paths.
