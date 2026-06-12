# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/stack-buffer-overflow.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on stack buffer diagnostics; expected diagnostics for stack-buffer-overflow; observable calls such as memset.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `memset`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `string.h`.
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `BOOOM`, `READ`, `LINE`, `NEXT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: {{READ of size 1 at 0x.* thread T0}}`; `CHECK: {{    #0 0x.* in main .*stack-buffer-overflow.cpp:}}[[@LINE-2]]`; `CHECK: {{Address 0x.* is located in stack of thread T0 at offset}}`; `CHECK-NEXT: in{{.*}}main{{.*}}stack-buffer-overflow.cpp`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
