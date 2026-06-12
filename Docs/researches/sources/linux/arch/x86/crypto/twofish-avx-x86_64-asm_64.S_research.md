# Research: sources/linux/arch/x86/crypto/twofish-avx-x86_64-asm_64.S

## Purpose
This file implements the x86_64 AVX Twofish engine that processes eight 128-bit blocks in parallel and exposes ECB/CBC decrypt wrappers for the glue layer.

## Important APIs and Data Structures
- Internal workers: `__twofish_enc_blk8`, `__twofish_dec_blk8`.
- Exported wrappers: `twofish_ecb_enc_8way`, `twofish_ecb_dec_8way`, `twofish_cbc_dec_8way`.
- Context layout offsets assume S-box tables at `s0..s3`, whitening keys at `w`, and round keys at `k`.
- Macro families implement Twofish lookup, `G` functions, round scheduling, and block transposition.
- Includes `glue_helper-asm-avx.S`.

## Control Flow
- Wrapper entry points load eight blocks, call the internal encrypt/decrypt worker, then store or CBC-postprocess output.
- The internal workers byte-swap and transpose inputs, apply pre-whitening, run the Twofish round schedule through macro-expanded `encrypt_cycle` or `decrypt_cycle`, then untranspose and apply output whitening before return.
- CBC decrypt uses the shared helper include to XOR decrypted blocks with previous ciphertext blocks.

## Dependencies
- AVX-capable x86_64 build.
- Generic Twofish context layout defined by the shared Twofish code.
- Shared load/store helper include.

## Integration Points
- Called by `twofish_avx_glue.c`.
- Coexists with scalar and 3-way Twofish implementations used for tails or non-AVX systems.

## Risks
- The file is tightly coupled to the memory layout of `struct twofish_ctx`.
- Mixed use of lookup tables, whitening keys, and transposition macros makes maintenance difficult.
- CBC correctness depends on preserving exact ciphertext order across packed AVX lanes.

## Test/Build Signals
- Build requires linkage against the Twofish context/table definitions and AVX assembler support.
- Testing should include 8-block bulk cases, ECB/CBC decrypt comparisons against scalar Twofish, and inputs that fall back into 3-way/scalar paths in the C glue.
