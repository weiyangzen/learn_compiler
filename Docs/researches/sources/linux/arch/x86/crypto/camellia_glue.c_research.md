# Research: sources/linux/arch/x86/crypto/camellia_glue.c

## Purpose
This file is the main x86 Camellia glue and key-schedule implementation. It defines the large Camellia S-box tables, builds the key schedule for 128/192/256-bit keys, exports scalar and 2-way assembly helpers, and registers the baseline cipher and skcipher algorithms.

## Important APIs/Data Structures
- Exported assembly-facing symbols: `__camellia_enc_blk`, `camellia_dec_blk`, `__camellia_enc_blk_2way`, `camellia_dec_blk_2way`, and `camellia_decrypt_cbc_2way`.
- Key setup APIs: internal `camellia_setup128`, `camellia_setup192`, `camellia_setup256`, and exported `__camellia_setkey`.
- Data structures:
  - `struct camellia_ctx` from `camellia.h`.
  - Large visible S-box tables such as `camellia_sp10011110` and peers consumed by the assembly backend.
- Registered algorithms:
  - `camellia` / `camellia-asm` as a block cipher.
  - `ecb(camellia)` and `cbc(camellia)` as skciphers.

## Control Flow
- `__camellia_setkey` validates key length, stores `key_length`, and dispatches to the correct schedule builder for 128-, 192-, or 256-bit keys.
- ECB and CBC walkers choose 2-way or scalar helpers depending on remaining block count.
- `camellia_decrypt_cbc_2way` handles the special `dst == src` case by copying the IV/ciphertext prefix into a small stack buffer before the XOR stage.
- Module init rejects Pentium 4 by default due to poor performance, unless overridden with the `force` module parameter.

## Dependencies
- Includes `camellia.h`, `ecb_cbc_helpers.h`, and standard kernel crypto/module headers.
- Supplies symbols consumed directly by `camellia-x86_64-asm_64.S` and indirectly by the AVX/AES-NI Camellia glue layers.
- Uses `linux/unaligned.h` and generic crypto helpers for key schedule and CBC tail handling.

## Integration Points
- This file is the root Camellia provider for x86: higher-width AVX modules reuse its key schedule and fallback block helpers.
- Registers with both the cipher API and skcipher API, so it anchors Camellia support for multiple kernel crypto consumers.
- The visible S-box tables are a strict ABI for the scalar assembly backend.

## Risks
- The key schedule code is large, hand-rolled, and difficult to validate by inspection.
- Any change to the visible S-box table names or ordering will break the assembly backend immediately.
- The P4 blacklist is performance policy embedded in the module; removing or changing it affects deployment behavior even though cryptographic correctness is unchanged.

## Test/Build Signals
- Exported symbols and visible tables show this file is the canonical C half of the x86 Camellia implementation.
- The module aliases `camellia` and `camellia-asm` indicate it is intended as a preferred accelerated provider rather than a separate algorithm family.
- Build and link success are strong signals that the C/assembly ABI for context layout and tables remains intact.
