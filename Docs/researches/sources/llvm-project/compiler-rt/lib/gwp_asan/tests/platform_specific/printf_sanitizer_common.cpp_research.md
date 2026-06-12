# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/platform_specific/printf_sanitizer_common.cpp

## Purpose
This file supplies the test harness's platform printf callback using sanitizer_common.

## Important APIs/Data Structures
It implements `gwp_asan::test::getPrintfFunction()` and returns `__sanitizer::Printf` as a `Printf_t`.

## Control Flow
The getter simply returns the sanitizer-common print function pointer.

## Dependencies
It depends on `optional/printf.h` and `sanitizer_common/sanitizer_common.h`.

## Integration Points
`BacktraceGuardedPoolAllocator` uses this callback for non-recoverable death tests where output goes to the normal sanitizer stream.

## Risks
The callback must match the restricted `Printf_t` contract expected by the optional signal handler. Linkage requires sanitizer_common objects in the unit-test runtime.

## Test/Build Signals
Successful unit-test linkage confirms the sanitizer printf provider is available. Crash-report death tests indirectly validate output.
