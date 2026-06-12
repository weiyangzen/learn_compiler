# Research: sources/linux/arch/x86/crypto/serpent-sse2-i586-asm_32.S

## Purpose
This file provides the 32-bit SSE2 Serpent implementation, encrypting or decrypting four blocks in parallel on x86 and serving as the SIMD backend for 32-bit Serpent glue.

## Important APIs and Data Structures
- Exported workers: `__serpent_enc_blk_4way` and `serpent_dec_blk_4way`.
- Macro families implement key mixing, linear transforms, and the eight Serpent S-boxes plus inverses.
- Uses `CTX %edx` and SSE registers `%xmm0`..`%xmm7` for bit-sliced state management.

## Control Flow
- `__serpent_enc_blk_4way` consumes four packed blocks, applies key addition and round macros across the Serpent schedule, and optionally XORs the result when the boolean `xor` argument is set.
- `serpent_dec_blk_4way` performs the inverse schedule for four blocks.
- The wrapper logic that decides when to invoke these routines lives in the higher-level SSE2 header and glue file.

## Dependencies
- 32-bit x86 kernel build with SSE2 support.
- Generic Serpent key schedule layout.
- Caller-provided packing/width selection from the C glue layer.

## Integration Points
- Wrapped by `serpent-sse2.h` under `CONFIG_X86_32`.
- Used by `serpent_sse2_glue.c` when the build target is 32-bit.

## Risks
- 32-bit calling conventions plus vector state make the interface fragile if prototypes or register assumptions change.
- The optional XOR mode means callers must pass the final boolean correctly; otherwise output semantics change.
- Maintenance cost is high because there is a separate, similar x86_64 SSE2 implementation.

## Test/Build Signals
- Build validation requires a 32-bit x86 kernel configuration with SSE2-enabled assembly support.
- Regression tests should compare four-block SIMD results and scalar results for both encrypt and decrypt, including XOR-enabled call sites.
