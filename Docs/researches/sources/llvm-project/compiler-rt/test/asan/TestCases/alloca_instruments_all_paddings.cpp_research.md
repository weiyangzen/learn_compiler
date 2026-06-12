# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/alloca_instruments_all_paddings.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on dynamic stack allocation redzones and unpoisoning; libc string interceptor behavior and strict string checks; public sanitizer interface calls; observable calls such as assert, __asan_region_is_poisoned.

Source notes/comments that clarify intent:
- MSVC does not support asan-instrument-dynamic-allocas yet

## Important APIs/Data Structures
Key local definitions observed in the source:
- `__attribute__`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `assert`
- `__asan_region_is_poisoned`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `sanitizer/asan_interface.h`, `assert.h`, `stdint.h`.
- Lit metadata: RUN=3, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `MSVC`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 -mllvm -asan-instrument-dynamic-allocas %s -o %t`
- `RUN: %clangxx_asan -O3 -mllvm -asan-instrument-dynamic-allocas %s -o %t`
- `RUN: %run %t 2>&1`
- `UNSUPPORTED: msvc`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
