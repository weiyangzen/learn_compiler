# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/invalid-pointer-pairs.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on invalid pointer comparison/subtraction diagnostics; expected diagnostics for invalid-pointer-pair; observable calls such as free, assert, malloc.

Source notes/comments that clarify intent:
- ALL-ERRORS: ERROR: AddressSanitizer: invalid-pointer-pair
- OK-NOT: ERROR
- FREE: freed by thread

## Important APIs/Data Structures
Key local definitions observed in the source:
- `f`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `free`
- `assert`
- `malloc`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `assert.h`, `stdlib.h`.
- Lit metadata: RUN=5, XFAIL=1.
- Compile-time symbols/macros observed: `CMP`, `ALL`, `ERRORS`, `SUB`, `FREE`, `ERROR`, `PTR1`, `PTR2`, `LINE`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t -mllvm -asan-detect-invalid-pointer-pair`
- `RUN: %env_asan_opts=detect_invalid_pointer_pairs=1 %run %t k 2>&1 | FileCheck %s -check-prefix=OK -allow-empty`
- `RUN: %env_asan_opts=detect_invalid_pointer_pairs=1 not %run %t g 2>&1 | FileCheck %s -check-prefix=CMP -check-prefix=ALL-ERRORS`
- `RUN: %env_asan_opts=detect_invalid_pointer_pairs=1 not %run %t s 2>&1 | FileCheck %s -check-prefix=SUB -check-prefix=ALL-ERRORS`
- `RUN: %env_asan_opts=detect_invalid_pointer_pairs=1 not %run %t f 2>&1 | FileCheck %s -check-prefix=FREE -check-prefix=ALL-ERRORS`
- `XFAIL: msvc`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
