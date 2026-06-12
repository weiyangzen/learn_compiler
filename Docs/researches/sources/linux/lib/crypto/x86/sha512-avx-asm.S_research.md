# Research: sources/linux/lib/crypto/x86/sha512-avx-asm.S

## Purpose
This file implements the AVX SHA-512 block transform for x86_64. It accelerates the message schedule with XMM vector operations while using 64-bit GPRs for the SHA-512 compression state.

## Important APIs/Data Structures
The exported symbol is `sha512_transform_avx(struct sha512_block_state *state, const u8 *data, size_t nblocks)`. The digest pointer, message pointer, and block count are passed in standard argument registers. The stack frame stores the 80-entry 64-bit message schedule and a two-entry `W + K` staging area. Read-only data includes `XMM_QWORD_BSWAP` and the 80-entry `K512` constant table.

## Control Flow
The prologue saves callee-saved registers, allocates and aligns the stack frame, then loops over 128-byte SHA-512 blocks. For each block, it loads the eight 64-bit digest words into GPRs. The macro loop byte-swaps initial message words, computes schedule pairs, and executes 80 rounds with scheduling leading round execution by one pair. After compression it adds the working state back into the digest, advances the message pointer, decrements the block count, and repeats.

## Dependencies
The file depends on `<linux/linkage.h>` and AVX/SSE vector instructions for byte swapping and schedule operations. CPU feature dispatch and kernel FPU management are outside this file in the SHA-512 x86 glue. The code assumes complete 128-byte blocks and a nonzero block count.

## Integration Points
The symbol is consumed by the x86 SHA-512 architecture implementation alongside other SHA-512 transforms in this directory. It shares the generic `sha512_block_state` memory layout and expects higher-level code to handle buffering, padding, and final digest formatting.

## Risks
The stack frame is large and manually indexed; schedule offsets must remain aligned with the macro formulas. The `RORQ` macro uses `shld` as a rotate substitute for performance on older Intel CPUs, so instruction changes can affect both correctness and timing. As with other AVX transforms, runtime dispatch must ensure usable FPU context and supported xfeatures.

## Test/Build Signals
Build signals include successful assembly and `sha512_transform_avx` symbol resolution. Test signals include SHA-512 known-answer vectors, single-block and multi-block randomized comparisons with the generic implementation, forced AVX dispatch, and block-count boundary tests.
