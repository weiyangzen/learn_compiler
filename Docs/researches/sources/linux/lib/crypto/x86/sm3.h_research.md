# Research: sources/linux/lib/crypto/x86/sm3.h

## Purpose
This header connects the x86-64 AVX SM3 transform to the generic SM3 implementation. It provides runtime dispatch and safe FPU wrapping for the optimized assembly path.

## Important APIs/Data Structures
The header declares `asmlinkage void sm3_transform_avx(struct sm3_block_state *state, const u8 *data, size_t nblocks)`. It defines `sm3_blocks_avx()` as the protected C wrapper, `DEFINE_STATIC_CALL(sm3_blocks_x86, sm3_blocks_generic)` as the dispatch slot, and a local `sm3_blocks()` entry point that invokes the selected static-call target.

## Control Flow
Calls to `sm3_blocks()` dispatch through `sm3_blocks_x86`. At initialization, `sm3_mod_init_arch()` checks AVX, BMI2, and available SSE/YMM xfeatures; if all are present, it updates the static call to `sm3_blocks_avx`. At call time, `sm3_blocks_avx()` uses `kernel_fpu_begin()` and `kernel_fpu_end()` when `irq_fpu_usable()` succeeds, otherwise it delegates to `sm3_blocks_generic()`.

## Dependencies
The file depends on x86 CPU feature helpers, `<asm/fpu/api.h>`, `<linux/static_call.h>`, the generic SM3 block state type, and the generic fallback `sm3_blocks_generic`.

## Integration Points
The generic SM3 library consumes this header through the architecture hook names `sm3_blocks` and `sm3_mod_init_arch`. The header is the only C-level bridge between generic SM3 code and `sm3-avx-asm_64.S`.

## Risks
Feature detection must stay aligned with the assembly instruction set. FPU availability is context-sensitive, so the generic fallback must remain correct and cheap enough for contexts where vector use is forbidden. Static-call replacement assumes boot CPU features are representative for the optimized path.

## Test/Build Signals
Signals include successful builds with x86 static-call support, SM3 crypto selftests, test vectors on AVX/BMI2-capable hardware, and fallback tests where vector use is unavailable or feature checks fail.
