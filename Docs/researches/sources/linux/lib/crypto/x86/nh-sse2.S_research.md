# Research: sources/linux/lib/crypto/x86/nh-sse2.S

## Purpose
This x86_64 assembly file implements the SSE2 accelerated NH hash core. It computes four NH passes over 16-byte strides and writes four 64-bit little-endian pass sums.

## Important APIs/Data Structures
The exported symbol is `nh_sse2(const u32 *key, const u8 *message, size_t message_len, __le64 hash[NH_NUM_PASSES])`. Register aliases name four pass accumulators, rolling key vectors, temporary XMM registers, and ABI arguments. The `_nh_stride` macro loads one 16-byte message stride and key stride, adds message words to four key windows, multiplies selected 32-bit lanes into 64-bit products, and accumulates pass sums.

## Control Flow
The function preloads three key vectors, zeroes four accumulators, and loops over 64-byte groups using four `_nh_stride` invocations. After the main loop, it handles one to three remaining 16-byte strides based on `message_len & 0x3f`. At completion it horizontally combines the two 64-bit lanes for each pass and stores four 64-bit sums to `hash`.

## Dependencies
The file depends on SSE2 instructions, x86_64 ABI, `<linux/linkage.h>`, and a caller guarantee that `message_len % 16 == 0`. It also assumes the caller has entered a valid FPU/SIMD section and selected this path only when SSE2 is available.

## Integration Points
`x86/nh.h` declares and dispatches to `nh_sse2()` for messages at least 64 bytes when AVX2 is unavailable or disabled. The generic NH layer owns padding, small-message handling, and final composition.

## Risks
The key pointer advances in lockstep with message strides, so off-by-one handling of remaining strides would corrupt all pass outputs. Horizontal summation must preserve little-endian 64-bit result semantics. The function does not validate message length alignment locally.

## Test/Build Signals
Assembly build success confirms symbol and instruction support. NH known-answer and generic-vs-SSE2 comparison tests across 64-byte multiples and 16/32/48-byte tails after a 64-byte group should catch loop and tail errors.
