# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/cpu_model_test.c

## Purpose
This x86 compiler-rt test exercises CPU feature detection plumbing through `__builtin_cpu_supports("avx2")`, but it is currently expected to fail.

## Important APIs/Data Structures
The only functional API is Clang/GCC's `__builtin_cpu_supports`. There are no custom data structures.

## Control Flow
`main()` checks whether the target is i386 or x86_64. On x86 it returns `4` if AVX2 is reported and `3` otherwise. On non-x86 it prints `skipped` and returns `0`, though lit requires x86.

## Dependencies
The file includes `<stdio.h>` and depends on compiler support for `__builtin_cpu_supports`. Lit requires `x86-target-arch` and `librt_has_x86`.

## Integration Points
The test links with `%librt`, but the observable call is the compiler builtin for runtime CPU support. The `XFAIL: *` directive documents that nonzero return is expected.

## Risks
Because both x86 branches return nonzero, the test cannot pass normally and relies on XFAIL semantics. It does not validate a specific AVX2 answer; it only distinguishes paths by exit code.

## Test/Build Signals
Lit treats the expected nonzero exit as an XFAIL. If the program unexpectedly returns `0` under the x86 requirements, that would be an unexpected pass/failure-mode change.
