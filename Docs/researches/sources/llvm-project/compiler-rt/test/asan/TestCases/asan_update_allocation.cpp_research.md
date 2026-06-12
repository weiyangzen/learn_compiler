# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/asan_update_allocation.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on dynamic stack allocation redzones and unpoisoning; public sanitizer interface calls; expected diagnostics for heap-use-after-free; observable calls such as __asan_update_allocation_context, malloc, atoi, free.

Source notes/comments that clarify intent:
- T0: allocated by thread T0 here
- T1: allocated by thread T1 here

## Important APIs/Data Structures
Key local definitions observed in the source:
- `UPDATE`
- `main`
- `thread`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_update_allocation_context`
- `malloc`
- `atoi`
- `free`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `sanitizer/asan_interface.h`, `stdlib.h`, `thread`.
- Lit metadata: RUN=5, REQUIRES=1.
- Compile-time symbols/macros observed: `UPDATE`, `ERROR`, `READ`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s --std=c++14 -o %t`
- `RUN: not %run %t 10 0 2>&1 | FileCheck %s --check-prefixes=CHECK,T0`
- `RUN: not %run %t 10000000 0 2>&1 | FileCheck %s --check-prefixes=CHECK,T0`
- `RUN: not %run %t 10 1 2>&1 | FileCheck %s --check-prefixes=CHECK,T1`
- `RUN: not %run %t 10000000 1 2>&1 | FileCheck %s --check-prefixes=CHECK,T1`
- `REQUIRES: stable-runtime`
- FileCheck expectations include: `CHECK: {{.*ERROR: AddressSanitizer: heap-use-after-free on address}}`; `CHECK: READ of size 1 at {{.*}} thread T0`; `CHECK: UPDATE`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
