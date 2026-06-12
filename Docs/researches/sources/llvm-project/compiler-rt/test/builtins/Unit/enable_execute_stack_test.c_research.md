# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/enable_execute_stack_test.c

## Purpose
Exercises `__enable_execute_stack` by copying executable code into a stack buffer, marking the containing stack page executable, flushing the instruction cache, and calling the copied function bytes.

## Important APIs/Data Structures
Declares `__enable_execute_stack(void *)` and `__clear_cache(void *, void *)`; uses `pfunc` as an `int(void)` function pointer; defines `func1` and `func2` either as native C functions or hard-coded x86_64 bytes for ARM64EC; `memcpy_f()` preserves ISA-selection low bits on ARM/MIPS while copying from an aligned function address.

## Control Flow
`main()` allocates `execution_buffer`, calls `__enable_execute_stack`, copies `func1` into the buffer, clears the instruction cache, executes it and expects `1`, then overwrites the buffer with `func2`, clears again, executes, and expects `2`.

## Dependencies
Depends on native execution, the compiler-rt builtin library, `memcpy`, stdio diagnostics, architecture-specific function pointer conventions, and `%run_nomprotect` so external mprotect restrictions do not invalidate the test. It is gated by `native-run` and `librt_has_enable_execute_stack`.

## Integration Points
Executed as a native compiler-rt Unit test for stack-execute support; it validates runtime memory permission behavior and instruction-cache coherence rather than arithmetic correctness.

## Risks
The copied-byte approach can fail on architectures with function descriptors, pointer authentication, strict W^X policies, insufficient cache flushing, or function sizes larger than the fixed 128-byte copy. ARM/MIPS low-bit handling and VE stack alignment are explicit portability pressure points.

## Test/Build Signals
Run command(s): `%clang_builtins %s %librt -o %t && %run_nomprotect %t`. Feature requirements: `native-run`, `librt_has_enable_execute_stack`.
