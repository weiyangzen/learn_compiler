# Research: sources/linux/arch/x86/crypto/camellia-x86_64-asm_64.S

## Purpose
This file implements the baseline x86-64 Camellia assembly backend: scalar single-block encrypt/decrypt and a two-block parallel variant. It provides the non-AES-NI fallback acceleration that the glue layer uses directly and that higher-width implementations use for small tails.

## Important APIs/Data Structures
- Public symbols: `__camellia_enc_blk`, `camellia_dec_blk`, `__camellia_enc_blk_2way`, `camellia_dec_blk_2way`.
- Context layout assumptions: `key_table` and `key_length`.
- Depends on external Camellia S-box tables named `camellia_sp10011110`, `camellia_sp22000222`, `camellia_sp03303033`, `camellia_sp00444404`, `camellia_sp02220222`, `camellia_sp30333033`, `camellia_sp44044404`, and `camellia_sp11101110`.
- Supports an `xor` boolean for the encrypt routines so callers can fold post-encryption XOR into the same primitive.

## Control Flow
- `__camellia_enc_blk` packs a single block, executes round groups with FL/FLINV layers, branches on `key_length` for 128-bit versus 192/256-bit schedules, and optionally XORs instead of storing directly.
- `camellia_dec_blk` chooses the maximum schedule offset from `key_length`, reverses the round/FL order, and writes the plaintext block.
- The 2-way routines duplicate the same logic over two blocks in parallel using separate AB/CD register pairs and two-block pack/unpack helpers.

## Dependencies
- Includes `linux/linkage.h` and `linux/cfi_types.h`.
- Requires the C file that defines the Camellia S-box tables and key schedule.
- Depends on the exact Camellia context layout used by `struct camellia_ctx`.

## Integration Points
- Declared in `camellia.h` and exported from `camellia_glue.c`.
- Used directly by the generic x86 Camellia glue and indirectly as fallback by AVX and AVX2 glue.
- The 2-way routines are specifically integrated into ECB/CBC helper walks for tail handling.

## Risks
- Hardcoded table names and context offsets create a tight ABI with the C glue.
- The `xor` variant is only implemented for encryption helpers; misuse by callers expecting symmetric behavior would be incorrect.
- The mixed use of rotations, byte swaps, and split 64-bit halves makes endianness errors hard to review.

## Test/Build Signals
- Exported symbol names line up with declarations in `camellia.h` and with glue-layer uses.
- The presence of both 1-way and 2-way entry points is a strong signal that request walkers are expected to tier work by width.
- If the large S-box tables were removed or renamed in the C file, this object would fail to link immediately.
