# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/global-overflow.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on global variable poisoning, symbolization, and initialization diagnostics; observable calls such as memset.

Source notes/comments that clarify intent:
- Issue #108194: Incomplete .debug_line at -O1 and above.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `memset`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `string.h`.
- Lit metadata: RUN=4, XFAIL=1.
- Compile-time symbols/macros observed: `XXX`, `YYY`, `ZZZ`, `BOOOM`, `READ`, `LINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `RUN: %clangxx_asan -O3 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- `XFAIL: target={{.*sparc.*}}`
- FileCheck expectations include: `CHECK: {{READ of size 1 at 0x.* thread T0}}`; `CHECK: {{    #0 0x.* in main .*global-overflow.cpp:}}[[@LINE-2]]`; `CHECK: {{0x.* is located 0 bytes after global variable}}`; `CHECK: {{.*YYY.* of size 10}}`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
