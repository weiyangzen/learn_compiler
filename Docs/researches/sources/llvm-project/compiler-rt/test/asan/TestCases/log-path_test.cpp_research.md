# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/log-path_test.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on observable calls such as malloc, memset, free.

Source notes/comments that clarify intent:
- FIXME: https://code.google.com/p/address-sanitizer/issues/detail?id=316
- Regular run.
- Good log_path.
- Invalid log_path in existing directory.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `malloc`
- `memset`
- `free`

## Control Flow
The lit harness has 15 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `stdlib.h`, `string.h`.
- Lit metadata: RUN=15, UNSUPPORTED=2.
- Compile-time symbols/macros observed: `FIXME`, `ERROR`, `INVALID`, `BAD`, `DIR`, `LONG`, `ARG`, `BOOOM`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `UNSUPPORTED: darwin-remote, android`
- `RUN: %clangxx_asan  %s -o %t`
- `RUN: not %run %t 2> %t.out`
- `RUN: FileCheck %s --check-prefix=CHECK-ERROR < %t.out`
- `RUN: rm -f %t.log.*`
- `RUN: %env_asan_opts=log_path=%t.log not %run %t 2> %t.out`
- `RUN: FileCheck %s --check-prefix=CHECK-ERROR < %t.log.*`
- `RUN: %env_asan_opts=log_path=/INVALID not %run %t 2> %t.out`
- `RUN: FileCheck %s --check-prefix=CHECK-INVALID < %t.out`
- `RUN: %env_asan_opts=log_path=/dev/null/INVALID not %run %t 2> %t.out`
- `RUN: FileCheck %s --check-prefix=CHECK-BAD-DIR < %t.out`
- `RUN: %python -c "for i in range(0, 10000): print(i, end='')" > %t.long_log_path`
- `RUN: %env_asan_opts=log_path=%{readfile:%t.long_log_path} \`
- `RUN: FileCheck %s --check-prefix=CHECK-LONG < %t.out`
- `RUN: %env_asan_opts=log_path=%t.log  %run %t ARG ARG ARG`
- `RUN: not cat %t.log.*`
- `UNSUPPORTED: system-windows`
- FileCheck expectations include: `CHECK-ERROR: ERROR: AddressSanitizer`; `CHECK-INVALID: ERROR: Can't open file: /INVALID`; `CHECK-BAD-DIR: ERROR: Can't create directory: /dev/null`; `CHECK-LONG: ERROR: Path is too long: 01234`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
