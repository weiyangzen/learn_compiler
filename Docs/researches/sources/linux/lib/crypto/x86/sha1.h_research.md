# Research: sources/linux/lib/crypto/x86/sha1.h

## Purpose
This header provides x86_64 SHA-1 architecture dispatch. It connects generic SHA-1 block processing to SSSE3, AVX, AVX2, and SHA-NI assembly implementations while preserving safe fallback behavior when the kernel FPU cannot be used.

## Important APIs/Data Structures
`DEFINE_X86_SHA1_FN` declares an assembly transform and creates a C wrapper that enters the kernel FPU section before calling it. The static call `sha1_blocks_x86` defaults to `sha1_blocks_generic`. The file declares `sha1_transform_avx2()` separately because `sha1_blocks_avx2()` chooses between AVX2 and AVX based on `SHA1_AVX2_BLOCK_OPTSIZE`.

## Control Flow
`sha1_blocks()` dispatches through the static call. During module initialization, `sha1_mod_init_arch()` selects SHA-NI first, then AVX2 when AVX, AVX2, BMI1, BMI2, and xstate support are present, then AVX, then SSSE3. Each SIMD wrapper falls back to `sha1_blocks_generic()` if `irq_fpu_usable()` is false.

## Dependencies
The header depends on `<asm/fpu/api.h>` for FPU guards and `<linux/static_call.h>` for low-overhead dispatch. It also uses x86 CPU feature predicates and generic SHA-1 block-state types from the including code.

## Integration Points
This file is the architecture hook used by the x86 SHA-1 implementation to override generic block processing. It integrates with assembly files in the same directory: `sha1-ni-asm.S`, `sha1-ssse3-and-avx.S`, and `sha1-avx2-asm.S`.

## Risks
The dispatch order matters for both correctness and performance; SHA-NI must not be bypassed by slower vector code, and AVX2 must not be selected without required xfeatures. The AVX2 threshold is a performance contract and can regress small messages if changed carelessly. FPU fallback must remain available for interrupt or atomic contexts.

## Test/Build Signals
Build signals are successful declarations against all assembly symbols and no static-call type mismatch. Test signals include feature-forced dispatch to every wrapper, SHA-1 known-answer vectors, short-message tests around the AVX2 threshold, and execution in contexts where `irq_fpu_usable()` returns false.
