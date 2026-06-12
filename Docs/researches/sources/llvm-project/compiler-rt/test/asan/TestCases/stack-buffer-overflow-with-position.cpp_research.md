# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/stack-buffer-overflow-with-position.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on stack buffer diagnostics; observable calls such as assert, atoi, memset, printf.

Source notes/comments that clarify intent:
- make sure BBB and CCC are not removed;

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `assert`
- `atoi`
- `memset`
- `printf`

## Control Flow
The lit harness has 15 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `string.h`, `stdio.h`, `stdlib.h`, `assert.h`.
- Lit metadata: RUN=15, REQUIRES=1, XFAIL=1.
- Compile-time symbols/macros observed: `AAA`, `BBB`, `CCC`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan -O2 %s -o %t`
- `RUN: not %run %t -2 2>&1 | FileCheck --check-prefix=CHECK-m2 %s`
- `RUN: not %run %t -1 2>&1 | FileCheck --check-prefix=CHECK-m1 %s`
- `RUN: %run %t 0`
- `RUN: %run %t 8`
- `RUN: not %run %t 9  2>&1 | FileCheck --check-prefix=CHECK-9  %s`
- `RUN: not %run %t 10 2>&1 | FileCheck --check-prefix=CHECK-10 %s`
- `RUN: not %run %t 30 2>&1 | FileCheck --check-prefix=CHECK-30 %s`
- `RUN: not %run %t 31 2>&1 | FileCheck --check-prefix=CHECK-31 %s`
- `RUN: not %run %t 41 2>&1 | FileCheck --check-prefix=CHECK-41 %s`
- `RUN: not %run %t 42 2>&1 | FileCheck --check-prefix=CHECK-42 %s`
- `RUN: not %run %t 62 2>&1 | FileCheck --check-prefix=CHECK-62 %s`
- `RUN: not %run %t 63 2>&1 | FileCheck --check-prefix=CHECK-63 %s`
- `RUN: not %run %t 73 2>&1 | FileCheck --check-prefix=CHECK-73 %s`
- `RUN: not %run %t 74 2>&1 | FileCheck --check-prefix=CHECK-74 %s`
- `XFAIL: msvc`
- `REQUIRES: shadow-scale-3`
- FileCheck expectations include: `CHECK-m2: 'AAA'{{.*}} <== {{.*}}underflows this variable`; `CHECK-m1: 'AAA'{{.*}} <== {{.*}}partially underflows this variable`; `CHECK-9: 'AAA'{{.*}} <== {{.*}}partially overflows this variable`; `CHECK-10: 'AAA'{{.*}} <== {{.*}}overflows this variable`; `CHECK-30: 'BBB'{{.*}} <== {{.*}}underflows this variable`; `CHECK-31: 'BBB'{{.*}} <== {{.*}}partially underflows this variable`; `CHECK-41: 'BBB'{{.*}} <== {{.*}}partially overflows this variable`; `CHECK-42: 'BBB'{{.*}} <== {{.*}}overflows this variable`; `CHECK-62: 'CCC'{{.*}} <== {{.*}}underflows this variable`; `CHECK-63: 'CCC'{{.*}} <== {{.*}}partially underflows this variable`; plus 2 more.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
