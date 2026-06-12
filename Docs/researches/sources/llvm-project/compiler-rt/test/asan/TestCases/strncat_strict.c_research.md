# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strncat_strict.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; expected diagnostics for heap-buffer-overflow; observable calls such as strncat, memset, malloc, strcmp, free.

Source notes/comments that clarify intent:
- Test strict_string_checks option in strncat function
- One of arguments points to not allocated memory.
- "to" is not zero-terminated.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `test1`
- `test2`
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `strncat`
- `memset`
- `malloc`
- `strcmp`
- `free`

## Control Flow
The lit harness has 7 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdlib.h`, `string.h`.
- Lit metadata: RUN=7.
- Compile-time symbols/macros observed: `CHECK1`, `NONSTRICT`, `STRICT`, `CHECK2`, `ERROR`, `READ`, `WRITE`.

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
- `RUN: not %run %t test1 2>&1 | FileCheck %s --check-prefix=CHECK1-NONSTRICT --check-prefix=CHECK1`
- `RUN: %env_asan_opts=strict_string_checks=false not  %run %t test1 2>&1 | FileCheck %s --check-prefix=CHECK1-NONSTRICT --check-prefix=CHECK1`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t test1 2>&1 | FileCheck %s --check-prefix=CHECK1-STRICT --check-prefix=CHECK1`
- `RUN: not %run %t test2 2>&1 | FileCheck %s --check-prefix=CHECK2-NONSTRICT --check-prefix=CHECK2`
- `RUN: %env_asan_opts=strict_string_checks=false not  %run %t test2 2>&1 | FileCheck %s --check-prefix=CHECK2-NONSTRICT --check-prefix=CHECK2`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t test2 2>&1 | FileCheck %s --check-prefix=CHECK2-STRICT --check-prefix=CHECK2`
- FileCheck expectations include: `CHECK1: {{.*ERROR: AddressSanitizer: heap-buffer-overflow on address}}`; `CHECK1-STRICT: READ of size 1`; `CHECK1-NONSTRICT: WRITE of size 3`; `CHECK2: {{.*ERROR: AddressSanitizer: heap-buffer-overflow on address}}`; `CHECK2-STRICT: READ of size 101`; `CHECK2-NONSTRICT: WRITE of size 2`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
