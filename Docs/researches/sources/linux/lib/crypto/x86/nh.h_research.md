# Research: sources/linux/lib/crypto/x86/nh.h

## Purpose
This header provides x86_64 SIMD dispatch for the NH epsilon-almost-universal hash function. It selects SSE2 or AVX2 assembly implementations for sufficiently large messages and falls back to generic code otherwise.

## Important APIs/Data Structures
Declared assembly functions are `nh_sse2()` and `nh_avx2()`, both taking key, message, byte length, and `__le64 hash[NH_NUM_PASSES]`. Static keys `have_sse2` and `have_avx2` record feature availability. `nh_arch()` is the local architecture hook and `nh_mod_init_arch()` is the init hook.

## Control Flow
`nh_arch()` accelerates only messages of at least 64 bytes, with SSE2 available and `irq_fpu_usable()` true. It enters a kernel FPU section, calls AVX2 if enabled else SSE2, leaves the FPU section, and returns true. Otherwise it returns false so generic NH handles the input. `nh_mod_init_arch()` enables SSE2 and, if AVX2 plus YMM xstate are available, AVX2.

## Dependencies
The header depends on `<asm/fpu/api.h>`, static keys, x86 CPU feature checks, xstate feature checks, NH constants from the including file, and the two assembly files in this group.

## Integration Points
The hook is consumed by the generic NH implementation, which can call `nh_arch()` opportunistically. The boolean return lets generic code remain responsible for small messages or unsupported contexts.

## Risks
SIMD use is gated by `irq_fpu_usable()` but still must be kept out of unsafe contexts. The 64-byte threshold assumes assembly startup cost only pays off at that size and that generic handles all smaller lengths equivalently. Message length alignment is guaranteed by the higher-level NH contract, not checked here.

## Test/Build Signals
Build success validates hook declarations. Runtime NH tests should compare generic, SSE2, and AVX2 outputs across lengths below, at, and above 64 bytes, including partial strides allowed by the algorithm.
