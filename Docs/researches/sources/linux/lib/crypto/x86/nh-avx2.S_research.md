# Research: sources/linux/lib/crypto/x86/nh-avx2.S

## Purpose
This x86_64 assembly file implements the AVX2 accelerated NH hash core. It processes two 16-byte NH strides at a time in YMM registers and computes four 64-bit pass sums.

## Important APIs/Data Structures
The exported symbol is `nh_avx2(const u32 *key, const u8 *message, size_t message_len, __le64 hash[NH_NUM_PASSES])`. Register aliases map pass accumulators, key vectors, temporaries, and ABI arguments. `_nh_2xstride` adds a 32-byte message vector to four key windows, multiplies selected 32-bit lanes to 64-bit products, and accumulates four pass vectors.

## Control Flow
The function initializes key vectors and zero accumulators, then loops over 64-byte message groups with two `_nh_2xstride` calls per group. The tail path handles remaining 16, 32, or 48 bytes: it processes 32 bytes when present, then zeroes the high half of vectors for a final single 16-byte stride. The done path horizontally sums four YMM lanes per pass into four 64-bit outputs, stores them, calls `vzeroupper`, and returns.

## Dependencies
The file depends on AVX2/YMM instructions, x86_64 ABI, `<linux/linkage.h>`, and the caller guarantee that `message_len % 16 == 0`. The dispatcher must ensure AVX2 and YMM xstate support and a valid kernel FPU context.

## Integration Points
`x86/nh.h` dispatches to `nh_avx2()` when message length is at least 64 bytes, AVX2 is enabled, and FPU context is usable. Generic NH code handles all unsupported contexts and algorithm-level wrapping.

## Risks
Tail handling is delicate because the final 16-byte case is processed using 32-byte machinery with high lanes explicitly cleared. `vzeroupper` is required before returning to avoid AVX/SSE transition penalties. Any change to `NH_NUM_PASSES` or key stride layout would require assembly updates.

## Test/Build Signals
Assembler success validates AVX2 syntax and symbol export. Runtime tests should compare AVX2 output against generic NH for lengths 64, 80, 96, 112, 128, and larger values to exercise every tail path.
