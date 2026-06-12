# Research: sources/linux/arch/x86/crypto/twofish.h

## Purpose
This header centralizes the internal x86 Twofish assembly interfaces so multiple glue modules can share the same scalar and 3-way block helpers.

## Important APIs and Data Structures
- Declares scalar block routines: `twofish_enc_blk`, `twofish_dec_blk`.
- Declares 3-way helpers: `__twofish_enc_blk_3way`, `twofish_dec_blk_3way`.
- Declares CBC-specific 3-way helper `twofish_dec_blk_cbc_3way`.
- Includes `crypto/twofish.h` and `crypto/b128ops.h`.

## Control Flow
- There is no runtime logic.
- The header exists so AVX and non-AVX glue files can mix scalar, 3-way, and mode-specific helpers without duplicating declarations.

## Dependencies
- Generic Twofish context definitions.
- Matching assembly/object files that export the declared symbols.

## Integration Points
- Included by `twofish_avx_glue.c` and `twofish_glue_3way.c`.
- Forms the internal ABI between C skcipher wrappers and x86 assembly implementations.

## Risks
- Any signature drift will affect several glue modules simultaneously.
- The header mixes scalar and multi-block helper declarations, so callers must choose the correct semantic variant.

## Test/Build Signals
- Link-time success across all Twofish glue modules is the main build signal.
- Functional validation is indirect via the consumers’ ECB/CBC paths.
