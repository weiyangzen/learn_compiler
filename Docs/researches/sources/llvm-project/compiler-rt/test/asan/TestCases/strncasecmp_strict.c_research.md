# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strncasecmp_strict.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; observable calls such as assert, memset.

Source notes/comments that clarify intent:
- Test strict_string_checks option in strncmp function

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `assert`
- `memset`

## Control Flow
The lit harness has 13 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `stdlib.h`, `stdio.h`, `string.h`, `ctype.h`.
- Lit metadata: RUN=13, XFAIL=1.
- Compile-time symbols/macros observed: `ERROR`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Libc or CRT implementation details can alter interceptor call paths and read sizes, especially under strict string checking.

## Test/Build Signals
- `RUN: %clang_asan %s -o %t`
- `RUN: %env_asan_opts=strict_string_checks=false %run %t a 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=true %run %t a 2>&1`
- `RUN: not %run %t b 2>&1 | FileCheck %s`
- `RUN: not %run %t c 2>&1 | FileCheck %s`
- `RUN: not %run %t d 2>&1 | FileCheck %s`
- `RUN: not %run %t e 2>&1 | FileCheck %s`
- `RUN: not %run %t f 2>&1 | FileCheck %s`
- `RUN: not %run %t g 2>&1 | FileCheck %s`
- `RUN: %env_asan_opts=strict_string_checks=false %run %t h 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t h 2>&1 | FileCheck %s`
- `RUN: %env_asan_opts=strict_string_checks=false %run %t i 2>&1`
- `RUN: %env_asan_opts=strict_string_checks=true not %run %t i 2>&1 | FileCheck %s`
- `XFAIL: target={{.*windows-(msvc.*|gnu)}}`
- FileCheck expectations include: `CHECK: {{.*}}ERROR: AddressSanitizer: stack-buffer-{{ov|und}}erflow on address`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
