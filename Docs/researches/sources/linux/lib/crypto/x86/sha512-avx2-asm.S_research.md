# Research: sources/linux/lib/crypto/x86/sha512-avx2-asm.S

## Purpose
This file provides the AVX2/BMI2 x86-64 SHA-512 compression implementation exposed as `sha512_transform_rorx`. It processes one or more 128-byte SHA-512 message blocks and updates the caller-provided `struct sha512_block_state`.

## Important APIs/Data Structures
The external ABI is `sha512_transform_rorx(struct sha512_block_state *state, const u8 *data, size_t nblocks)`. The routine uses 64-bit general registers for the eight SHA-512 working variables, YMM registers for message schedule vectors, and stack frame slots such as `frame_XFER`, `frame_INP`, and `frame_INPEND`. Constant data includes the 80-entry `K512` table and shuffle masks such as `PSHUFFLE_BYTE_FLIP_MASK` for big-endian input conversion.

## Control Flow
The function saves callee-saved registers, aligns a private stack frame, converts `nblocks` to an end pointer, and loads the current digest. Each block enters `.Lloop0`, byte-swaps the first 16 message words with AVX2 shuffles, runs scheduled four-round groups through `.Lloop1`, completes the remaining rounds through `.Lloop2`, adds the working variables back into the digest state, advances by 128 bytes, and repeats until the end pointer is reached. It finishes with `vzeroupper`, restores registers, and returns.

## Dependencies
The assembly depends on x86-64 AVX2 vector instructions and BMI2 `rorx`; dispatch gating is expected outside this file. It includes Linux assembler/linkage macros and relies on the SHA-512 state layout used by the generic crypto code.

## Integration Points
`sha512.h` declares this symbol and wraps it with kernel FPU protection before installing it through a static call when AVX2 and BMI2 are available. The generic SHA-512 library calls the selected `sha512_blocks()` path rather than calling this assembly directly.

## Risks
The code assumes the caller passes at least one full block and that FPU/vector state has been prepared. Incorrect CPU feature dispatch, state layout drift, stack-frame offset mistakes, or missed `vzeroupper` handling would corrupt crypto output or affect later vector users. As with all hand-written crypto assembly, test vectors are the main guard against subtle schedule or endian regressions.

## Test/Build Signals
Build coverage comes from assembling this file for x86 crypto configurations that enable the optimized SHA-512 code. Runtime validation should include SHA-512 known-answer tests, multi-block inputs, non-default dispatch combinations, and comparison against `sha512_blocks_generic`.
