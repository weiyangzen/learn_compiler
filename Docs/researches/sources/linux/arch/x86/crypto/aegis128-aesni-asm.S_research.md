# Research: sources/linux/arch/x86/crypto/aegis128-aesni-asm.S

## Purpose
This file is the x86_64 AES-NI + SSE4.1 assembly core for the AEGIS-128 AEAD algorithm. It implements state initialization, associated-data absorption, bulk encrypt/decrypt, tail handling, and final tag computation.

## Important APIs/Data Structures
- Exported assembly entry points: `aegis128_aesni_init`, `aegis128_aesni_ad`, `aegis128_aesni_enc`, `aegis128_aesni_dec`, `aegis128_aesni_enc_tail`, `aegis128_aesni_dec_tail`, and `aegis128_aesni_final`.
- Register-level state model: five 128-bit state registers (`STATE0`..`STATE4`) plus temporaries and a loaded key/message register.
- Macros: `aegis128_update`, `load_partial`, `store_partial`, `encrypt_block`, `decrypt_block`.
- Constants: `.Laegis128_const_0`, `.Laegis128_const_1`, and `.Lzeropad_mask`.

## Control Flow
Initialization XORs the IV with the key, seeds the five-state pipeline with constants, then performs ten update rounds alternating key and IV mixing. Associated data is absorbed blockwise with padding for a final partial block. Encryption/decryption operate in unrolled groups of five blocks, updating the state after each block and rotating which logical state register receives the new message mix. Tail functions use overlapping scalar loads/stores to handle 1..15 byte fragments. The final routine folds associated-data and ciphertext lengths into the state and derives the authentication tag.

## Dependencies
- Uses AES-NI instructions (`aesenc`) and SSE4.1 insertion/extraction helpers.
- Expects the C glue layer to provide aligned state/key buffers and to enforce preconditions like nonzero block lengths.

## Integration Points
- Called directly from `aegis128-aesni-glue.c` while the kernel FPU/SIMD context is active.
- The exported symbol set matches the `asmlinkage` declarations in the glue file exactly.

## Risks
- The unrolled state-rotation logic is performance-oriented and easy to break with seemingly small edits.
- Partial-load/store macros are subtle and assume exact calling-register conventions.
- There are no runtime feature checks here; the glue layer must prevent execution on unsupported CPUs.

## Test/Build Signals
- Build signal is successful assembly into `aegis128-aesni-asm.o`.
- Functional signal is successful AEAD registration plus correct encryption/decryption/tag validation through the glue-layer crypto API.
