# Research: sources/linux/lib/crypto/x86/sm3-avx-asm_64.S

## Purpose
This file implements the x86-64 AVX/BMI2 optimized SM3 compression function `sm3_transform_avx`. It processes 64-byte SM3 message blocks and updates an eight-word SM3 chaining state.

## Important APIs/Data Structures
The external ABI is `sm3_transform_avx(struct sm3_block_state *state, const u8 *data, size_t nblocks)`. The implementation maps SM3 state words to fixed offsets `state_h0` through `state_h7`, uses GPRs for scalar working variables, XMM registers for message words and schedule expansion, a stack work area for intermediate `W` and `W'` values, and a `.Lbe32mask` byte-swap mask.

## Control Flow
The function saves callee-saved registers, aligns stack storage, loads the initial state, then loops over each block. It loads and endian-swaps initial message words, interleaves rounds 0-63 with schedule generation using macros such as `R1`, `R2`, `SCHED_W_0`, `SCHED_W_1`, and `SCHED_W_2`, xors the result into the chaining state as required by SM3, decrements `nblocks`, and repeats. It clears vector state with `vzeroall`, restores registers, and returns.

## Dependencies
The code depends on x86-64 AVX instructions and BMI2-style rotate support as selected by the wrapper in `sm3.h`. It relies on Linux assembler macros and on the exact memory layout of `struct sm3_block_state`.

## Integration Points
`sm3.h` declares this symbol and exposes it through `sm3_blocks_avx()` under FPU protection. The optimized path is installed by a static call when AVX, BMI2, SSE, and YMM state support are available.

## Risks
The function assumes the caller provides full blocks and has already made kernel vector/FPU state usable. Any mismatch between the state offsets, SM3 schedule constants, byte ordering, or dispatch feature checks will cause digest mismatches. The final `vzeroall` behavior is also part of the integration contract with x86 vector state hygiene.

## Test/Build Signals
Important signals are successful x86-64 assembly builds, SM3 known-answer tests, multi-block tests, and comparisons against `sm3_blocks_generic` under both optimized and fallback dispatch paths.
