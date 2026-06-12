# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/invalid-pointer-pairs-subtract-success.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on invalid pointer comparison/subtraction diagnostics; expected diagnostics for invalid-pointer-pair; observable calls such as malloc, free.

Source notes/comments that clarify intent:
- Heap allocated memory.
- Global variable.
- Stack variable.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `bar`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `free`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `assert.h`, `stdlib.h`.
- Lit metadata: RUN=3.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t -mllvm -asan-detect-invalid-pointer-pair`
- `RUN: %env_asan_opts=detect_invalid_pointer_pairs=2 %run %t`
- `RUN: %env_asan_opts=detect_invalid_pointer_pairs=2,detect_stack_use_after_return=0 %run %t`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
