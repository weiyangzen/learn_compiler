# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strcmp.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; observable calls such as assert, strcmp.

Source notes/comments that clarify intent:
- Very rarely `s1[-1]` happens to be '1', resulting in `strcmp` needing to
- check 2 bytes before failing, rather than 1 - this should still pass

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `assert`
- `strcmp`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdlib.h`, `string.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `ERROR`, `READ`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clang_asan %s -o %t`
- `RUN: %env_asan_opts=intercept_strcmp=false %run %t 2>&1`
- `RUN: %env_asan_opts=intercept_strcmp=true not %run %t 2>&1 | FileCheck %s`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: {{.*ERROR: AddressSanitizer: stack-buffer-underflow on address}}`; `CHECK: READ of size {{[12]}}`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
