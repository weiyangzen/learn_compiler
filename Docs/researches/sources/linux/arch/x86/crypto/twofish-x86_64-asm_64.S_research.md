# Research: sources/linux/arch/x86/crypto/twofish-x86_64-asm_64.S

## Purpose
This file implements the baseline x86_64 scalar Twofish block encrypt/decrypt routines used directly by the classic cipher registration and as a fallback for higher-level parallel wrappers.

## Important APIs and Data Structures
- Exported symbols: `twofish_enc_blk` and `twofish_dec_blk`.
- Uses 64-bit general-purpose registers to hold and transform the four-word Twofish state.
- Encodes Twofish table lookups, whitening, and round sequencing directly in assembly.

## Control Flow
- `twofish_enc_blk` performs one-block input load, whitening, round processing, and output store.
- `twofish_dec_blk` performs the inverse process in reverse round order.
- No mode logic is present in this file.

## Dependencies
- x86_64 kernel assembler environment.
- Shared Twofish key schedule layout expected by the generic core.

## Integration Points
- Exported for use by `twofish_glue.c`, `twofish_glue_3way.c`, and `twofish_avx_glue.c`.
- Declared in `twofish.h`.

## Risks
- This is common fallback code; a bug here propagates into all mode wrappers and all unsupported-width tails.
- The assembly contracts must stay synchronized with the generic `struct twofish_ctx`.

## Test/Build Signals
- Build requires successful assembly and symbol export.
- One-block known-answer tests and cross-checks against higher-level wrappers are the key functional signals.
