# Research: sources/linux/lib/crypto/x86/sha256-avx2-asm.S

## Purpose
This source implements the AVX2/BMI2 SHA-256 transform, named `sha256_transform_rorx`. It schedules two blocks at a time where possible and uses `rorx` plus 256-bit vector scheduling for higher throughput.

## Important APIs/Data Structures
The exported symbol is `sha256_transform_rorx(struct sha256_block_state *state, const u8 *data, size_t nblocks)`. YMM registers hold paired message schedule vectors for two blocks, XMM aliases handle the one-block tail, and GPRs hold the eight SHA-256 state words. The stack frame includes a 512-byte `W + K` transfer area for two blocks, saved input/end pointers, and saved context pointer. Constants are duplicated in `K256` so each YMM lane pair receives the same SHA-256 round constants.

## Control Flow
The function computes a pointer to the last block and branches to a single-block path when needed. For paired blocks, it loads and byte-swaps two blocks, transposes them into YMM lanes, schedules and compresses the first block, then reuses stored schedule data to compress the second block. If an odd final block remains, it uses the XMM tail path and rejoins the common loop. The epilogue restores registers and issues `vzeroupper`.

## Dependencies
The implementation depends on `<linux/linkage.h>`, AVX2 vector instructions, and BMI2 `rorx`. `sha256.h` gates this path on AVX, AVX2, BMI2, and xstate support and wraps calls with kernel FPU ownership.

## Integration Points
`sha256.h` wires this symbol into `sha256_blocks_avx2()` and selects it when SHA-NI and Zhaoxin PHE are not chosen and the CPU supports the required AVX2/BMI2 feature set. It shares generic SHA-256 state layout with the other x86 transforms.

## Risks
The two-block schedule reuse is high-risk for off-by-one and odd-block handling bugs. The function has separate paired, single-block, and final-tail paths that must all update the same state layout. Missing `vzeroupper` or incorrect CPU gating can create performance or correctness problems outside this file.

## Test/Build Signals
Build signals are clean assembly and `sha256_transform_rorx` resolution. Test signals include SHA-256 known-answer vectors, forced AVX2/BMI2 dispatch, block counts 1, 2, 3, and larger odd/even values, and randomized comparisons against generic SHA-256.
