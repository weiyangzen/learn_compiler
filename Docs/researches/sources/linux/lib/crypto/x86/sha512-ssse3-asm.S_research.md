# Research: sources/linux/lib/crypto/x86/sha512-ssse3-asm.S

## Purpose
This file implements an SSSE3 x86-64 SHA-512 compression function named `sha512_transform_ssse3`. It is the fallback optimized implementation for machines with SSSE3 but without newer AVX-class support.

## Important APIs/Data Structures
The exported assembly symbol has the ABI `sha512_transform_ssse3(struct sha512_block_state *state, const u8 *data, size_t nblocks)`. The implementation represents SHA-512 state words in general-purpose registers, uses XMM registers for two-word scheduling, stores scheduled words in stack frame slots such as `frame_W` and `frame_WK`, and uses `XMM_QWORD_BSWAP` plus the `K512` round constants.

## Control Flow
The routine saves callee-saved registers, allocates and aligns a stack frame, and enters `.Lupdateblock` for each 128-byte message block. It loads eight digest words, expands input words with `pshufb` endian conversion, interleaves message schedule generation with two SHA-512 rounds at a time, adds the final working variables back into the digest, advances the message pointer, decrements the block count, and loops until all blocks are processed.

## Dependencies
The file depends on SSSE3 `pshufb` and SSE2-style XMM arithmetic, Linux assembler macros, and the generic SHA-512 state layout. CPU feature selection and FPU state ownership are handled by the C wrapper, not in this assembly body.

## Integration Points
`sha512.h` declares `sha512_transform_ssse3` via the wrapper macro and may install `sha512_blocks_ssse3` into the `sha512_blocks_x86` static call on SSSE3-capable systems. This file therefore integrates into the kernel crypto hash path as one candidate block transform.

## Risks
The function requires valid FPU use context and a correct `nblocks` count. The message schedule is tightly coupled to stack offsets and macro expansion, so assembler or macro changes can silently affect correctness. Since the symbol operates on raw state memory, mismatched state layout or endian handling would produce invalid digests.

## Test/Build Signals
Useful signals are successful x86 assembly builds, crypto selftests for SHA-512, known-answer tests for one-block and multi-block messages, and dispatch tests proving the SSSE3 path agrees with the generic implementation.
