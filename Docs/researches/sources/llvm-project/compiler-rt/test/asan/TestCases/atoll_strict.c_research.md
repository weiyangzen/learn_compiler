# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/atoll_strict.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; expected diagnostics for heap-buffer-overflow; observable calls such as memset, atoll, assert, malloc, strcmp.

Source notes/comments that clarify intent:
- Test strict_string_checks option in atoll function
- Last symbol is non-digit
- Single non-digit symbol
- Incorrect number format

## Important APIs/Data Structures
Key local definitions observed in the source:
- `test1`
- `test2`
- `test3`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `memset`
- `atoll`
- `assert`
- `malloc`
- `strcmp`
- `free`

## Control Flow
The lit harness has 10 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdlib.h`, `string.h`.
- Lit metadata: RUN=10.
- Compile-time symbols/macros observed: `CHECK1`, `CHECK2`, `CHECK3`, `ERROR`, `READ`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clang_asan %s -o %t`
- `RUN: %run %t test1 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=false %run %t test1 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t test1 2>&1 | FileCheck %s --check-prefix=CHECK1`
- `RUN: %run %t test2 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=false %run %t test2 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t test2 2>&1 | FileCheck %s --check-prefix=CHECK2`
- `RUN: %run %t test3 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=false %run %t test3 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t test3 2>&1 | FileCheck %s --check-prefix=CHECK3`
- FileCheck expectations include: `CHECK1: {{.*ERROR: AddressSanitizer: heap-buffer-overflow on address}}`; `CHECK1: READ of size 11`; `CHECK2: {{.*ERROR: AddressSanitizer: heap-buffer-overflow on address}}`; `CHECK2: READ of size 2`; `CHECK3: {{.*ERROR: AddressSanitizer: heap-buffer-overflow on address}}`; `CHECK3: READ of size 11`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
