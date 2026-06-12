# Research: sources/linux/lib/crypto/x86/sha256-avx-asm.S

## Purpose
This file implements a SHA-256 block transform using AVX-encoded SIMD instructions on x86_64. It processes one 64-byte block at a time and uses vector operations to accelerate message scheduling.

## Important APIs/Data Structures
The exported symbol is `sha256_transform_avx(struct sha256_block_state *state, const u8 *data, size_t nblocks)`. GPRs hold the eight SHA-256 working words, while XMM registers hold four-word message schedule vectors and shuffle masks. A small stack frame stores the end pointer, current input pointer, and the current `W + K` transfer vector. The `K256` table, byte-flip mask, and shuffle constants are stored in read-only constant sections.

## Control Flow
The prologue saves callee-saved registers, aligns the stack, converts `nblocks` to an end pointer, and loads the initial state. For each block, it byte-swaps the first 16 message words, runs three scheduling loops that generate rounds 0-47 while extending the message schedule, runs the final rounds without further scheduling, adds the compressed state into memory, advances the input pointer, and loops until the end pointer is reached.

## Dependencies
The file depends on `<linux/linkage.h>` and AVX support for VEX-encoded vector instructions. It is called through the wrapper in `sha256.h`, which checks FPU availability and CPU features before entering this transform.

## Integration Points
`sha256.h` declares this through `DEFINE_X86_SHA256_FN(sha256_blocks_avx, sha256_transform_avx)`. It is selected when AVX is available but SHA-NI and the AVX2/BMI2 path are not selected.

## Risks
The implementation reuses argument registers as scratch registers after saving necessary values on the stack, so stack offsets and register aliases are sensitive. Input length must be in complete blocks. Because it uses AVX state, callers must preserve kernel FPU rules and avoid invoking it from unsuitable contexts.

## Test/Build Signals
Build signals include successful assembly and symbol linkage. Test signals include SHA-256 known-answer vectors, single-block and multi-block randomized comparisons with generic SHA-256, forced AVX dispatch, and FPU-unusable fallback coverage in the C wrapper.
