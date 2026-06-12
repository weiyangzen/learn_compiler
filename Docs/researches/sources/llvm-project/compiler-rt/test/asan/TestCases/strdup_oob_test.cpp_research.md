# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strdup_oob_test.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on libc string interceptor behavior and strict string checks; expected diagnostics for heap-buffer-overflow; observable calls such as strdup.

Source notes/comments that clarify intent:
- When built as C on Linux, strdup is transformed to __strdup.
- Unwind problem on arm: "main" is missing from the allocation stack trace.
- FIXME: We fail to intercept strdup with the dynamic WinASan RTL, so it's not
- in the stack trace.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `strdup`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `string.h`.
- Lit metadata: RUN=5, REQUIRES=1, XFAIL=1.
- Compile-time symbols/macros observed: `FIXME`, `RTL`, `BOOM`, `LINE`, `LABEL`, `SUMMARY`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O3 -xc %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `REQUIRES: (arm-target-arch || armhf-target-arch), fast-unwinder-works`
- `XFAIL: win32-dynamic-asan`
- FileCheck expectations include: `CHECK: AddressSanitizer: heap-buffer-overflow`; `CHECK: #0 {{.*}}main {{.*}}strdup_oob_test.cpp:[[@LINE-2]]`; `CHECK-LABEL: allocated by thread T{{.*}} here:`; `CHECK: #{{[01]}} {{.*}}strdup`; `CHECK: #{{.*}}main {{.*}}strdup_oob_test.cpp:[[@LINE-6]]`; `CHECK-LABEL: SUMMARY`; `CHECK: strdup_oob_test.cpp:[[@LINE-7]]`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
