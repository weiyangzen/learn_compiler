# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/inline.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on observable calls such as malloc, free, exit.

Source notes/comments that clarify intent:
- Test that no_sanitize_address attribute applies even when the function would
- be normally inlined.
- MSVC doesn't apply __declspec(no_sanitize_address) to inlined functions
- (i.e. it contains this bug)

## Important APIs/Data Structures
Key local definitions observed in the source:
- `f`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `free`
- `exit`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `defines.h`, `stdlib.h`.
- Lit metadata: RUN=1, XFAIL=1.
- Compile-time symbols/macros observed: `MSVC`, `ATTRIBUTE_NO_SANITIZE_ADDRESS`, `BOOOM`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O3 %s -o %t && %run %t`
- `XFAIL: msvc`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
