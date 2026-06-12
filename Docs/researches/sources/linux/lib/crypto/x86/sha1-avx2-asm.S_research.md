# Research: sources/linux/lib/crypto/x86/sha1-avx2-asm.S

## Purpose
This assembly file implements the AVX2-optimized SHA-1 block transform for x86_64. It is tuned for larger inputs and is selected by the x86 SHA-1 dispatch layer when AVX2 plus BMI support are available.

## Important APIs/Data Structures
The exported symbol is `sha1_transform_avx2(struct sha1_block_state *state, const u8 *data, size_t nblocks)`. The state is five 32-bit SHA-1 words in memory. The implementation uses YMM registers for message schedule precomputation, a stack work area for two iterations of `W + K`, and GPRs for the scalar SHA-1 working variables. Constants include the four SHA-1 round constants and a byte-swap shuffle mask.

## Control Flow
The generated `SHA1_VECTOR_ASM` prologue saves callee-saved registers, aligns the stack, clears upper vector state, and initializes pointers. `SHA1_PIPELINED_MAIN_BODY` precomputes schedule data for two blocks, then loops over blocks while interleaving message-schedule work and scalar round execution. It updates the five-word hash state after each block and advances input pointers carefully to avoid reading beyond the available data. The epilogue clears upper vector state again and restores registers.

## Dependencies
The file depends on `<linux/linkage.h>` and the calling convention expected by `sha1.h`. It requires AVX2, BMI1, and BMI2 only through dispatch policy in the header; this assembly itself uses AVX2 vector instructions and assumes the caller has entered a usable kernel FPU context.

## Integration Points
`sha1.h` declares `sha1_transform_avx2()` and wraps it in `sha1_blocks_avx2()`. That wrapper chooses this transform only when `nblocks >= SHA1_AVX2_BLOCK_OPTSIZE`; smaller inputs fall back to the AVX transform because setup overhead dominates.

## Risks
The two-block pipeline and stack layout are easy to break with register allocation or frame-size changes. Incorrect upper-vector cleanup can affect later kernel FPU users. The transform assumes complete 64-byte blocks and a nonzero block count; buffering and final SHA-1 padding are handled elsewhere.

## Test/Build Signals
Build signals are successful assembly and no unresolved `sha1_transform_avx2` reference. Test signals include SHA-1 known-answer tests, randomized multi-block comparisons to the generic implementation, block counts around the AVX2 threshold, and CPU-feature dispatch tests that verify the AVX2 path is not used without usable xstate.
