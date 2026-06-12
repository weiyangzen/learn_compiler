# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strcasestr_strict.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; expected diagnostics for heap-buffer-overflow; observable calls such as malloc, memset, strcasestr, assert, free.

Source notes/comments that clarify intent:
- Test strict_string_checks option in strcasestr function
- There's no interceptor for strcasestr on Windows

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `memset`
- `strcasestr`
- `assert`
- `free`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdlib.h`, `string.h`.
- Lit metadata: RUN=3, XFAIL=1.
- Compile-time symbols/macros observed: `_GNU_SOURCE`, `ERROR`, `READ`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clang_asan %s -o %t && %run %t 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=false %run %t 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t 2>&1 | FileCheck %s`
- `XFAIL: target={{.*windows-(msvc.*|gnu)}}`
- FileCheck expectations include: `CHECK: {{.*ERROR: AddressSanitizer: heap-buffer-overflow on address}}`; `CHECK: READ of size 101`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
