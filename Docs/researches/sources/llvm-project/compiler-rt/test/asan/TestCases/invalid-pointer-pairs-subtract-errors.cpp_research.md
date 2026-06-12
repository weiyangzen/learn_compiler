# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/invalid-pointer-pairs-subtract-errors.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on invalid pointer comparison/subtraction diagnostics; expected diagnostics for invalid-pointer-pair; observable calls such as malloc, free.

Source notes/comments that clarify intent:
- Heap allocated memory.
- Global variables.
- Stack variables.
- Mixtures.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `foo`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `free`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdlib.h`.
- Lit metadata: RUN=2, XFAIL=1.
- Compile-time symbols/macros observed: `ERROR`, `LINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t -mllvm -asan-detect-invalid-pointer-pair`
- `RUN: %env_asan_opts=detect_invalid_pointer_pairs=2:halt_on_error=0 %run %t 2>&1 | FileCheck %s`
- `XFAIL: msvc`
- FileCheck expectations include: `CHECK: ERROR: AddressSanitizer: invalid-pointer-pair`; `CHECK: #{{[0-9]+ .*}} in main {{.*}}invalid-pointer-pairs-subtract-errors.cpp:[[@LINE+1]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
