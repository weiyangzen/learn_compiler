# Research: sources/linux/arch/x86/crypto/twofish-i586-asm_32.S

## Purpose
This assembly file implements the 32-bit scalar Twofish block encrypt/decrypt routines used as the baseline optimized backend on x86.

## Important APIs and Data Structures
- Exported symbols: `twofish_enc_blk` and `twofish_dec_blk`.
- Uses general-purpose registers `%eax`, `%ebx`, `%ecx`, and `%edx` to hold the Four-word Twofish state.
- Encodes the Twofish round function and key-dependent table lookups directly in assembly.

## Control Flow
- `twofish_enc_blk` loads a single block, applies input whitening, iterates through the Twofish round schedule, and stores the encrypted result.
- `twofish_dec_blk` mirrors the process in reverse round order with output whitening reversed.
- Higher-level mode sequencing is handled elsewhere; this file only implements one-block transforms.

## Dependencies
- 32-bit x86 kernel assembler environment.
- Shared Twofish context layout and key tables.

## Integration Points
- Called from higher-level glue such as `twofish_glue.c`, `twofish_glue_3way.c`, and AVX glue tail paths via shared declarations in `twofish.h`.

## Risks
- Scalar assembly is performance-critical fallback code, so regressions here affect every higher-level implementation.
- The file’s correctness depends on exact key/table offsets matching the generic Twofish context.

## Test/Build Signals
- Build requires 32-bit assembly support and exported symbol linkage.
- Functional tests should compare one-block encrypt/decrypt to known-answer vectors and to any generic C reference implementation.
