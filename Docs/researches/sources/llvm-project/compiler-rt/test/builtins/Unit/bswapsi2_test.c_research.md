# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/bswapsi2_test.c

## Purpose
This test validates compiler-rt's 32-bit byte-swap helper `__bswapsi2`.

## Important APIs/Data Structures
It declares `extern uint32_t __bswapsi2(uint32_t)` and defines `test__bswapsi2()` to compare returned and expected `uint32_t` values.

## Control Flow
`main()` checks a full four-byte pattern and a sparse low-byte pattern. Each case invokes the helper wrapper and stops on the first failure.

## Dependencies
The file includes `<math.h>`, `<stdint.h>`, `<stdio.h>`, and `<stdlib.h>`. The active dependencies are integer typedefs and printing. Lit excludes ARMv6-M and requires `librt_has_bswapsi2`.

## Integration Points
The direct symbol declaration and `%librt` link make this an ABI-level test for the compiler-rt helper rather than a test of compiler intrinsic expansion.

## Risks
Only two cases are covered, so the test is a smoke test for byte order rather than exhaustive validation. It assumes the helper returns a pure byte reversal with no target-specific endianness adjustment.

## Test/Build Signals
Success exits `0`. Failure prints the input, actual output, and expected output in hexadecimal and exits `1`.
