# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/bswapdi2_test.c

## Purpose
This unit test checks compiler-rt's 64-bit byte-swap helper `__bswapdi2`.

## Important APIs/Data Structures
The test declares `extern uint64_t __bswapdi2(uint64_t)`. `test__bswapdi2()` compares the helper's output against an expected `uint64_t` and emits diagnostics on mismatch.

## Control Flow
`main()` runs two representative cases: a full-pattern byte reversal and a sparse value that confirms both 32-bit halves and zero bytes move correctly. The first failing case returns `1`.

## Dependencies
It includes `<math.h>`, `<stdint.h>`, `<stdio.h>`, and `<stdlib.h>`, though only fixed-width integer and printing support are materially used. Lit excludes ARMv6-M and requires `librt_has_bswapdi2`.

## Integration Points
The file links `%librt` and directly exercises the runtime ABI helper. It is part of compiler-rt's builtins unit suite for targets where byte-swap is lowered to a library call.

## Risks
Coverage is intentionally minimal and does not test every byte position independently beyond the selected patterns. The printf message names `test__bswapsi2`, which is a diagnostic typo and not a behavior issue.

## Test/Build Signals
The lit command builds and runs the binary. Passing signal is exit `0`; mismatches print actual and expected hexadecimal values and exit `1`.
