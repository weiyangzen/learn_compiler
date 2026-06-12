# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/print_summary.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on expected diagnostics for heap-use-after-free; observable calls such as free.

Source notes/comments that clarify intent:
- SOURCE: ERROR: AddressSanitizer: heap-use-after-free
- MODULE: ERROR: AddressSanitizer: heap-use-after-free
- MISSING: ERROR: AddressSanitizer: heap-use-after-free
- MISSING-NOT: SUMMARY

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `free`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Lit metadata: RUN=4.
- Compile-time symbols/macros observed: `SOURCE`, `MODULE`, `MISSING`, `ERROR`, `SUMMARY`, `LINE`, `NOT`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: not %run %t 2>&1 | FileCheck %s --check-prefix=SOURCE`
- `RUN: %env_asan_opts=symbolize=false not %run %t 2>&1 | FileCheck %s --check-prefix=MODULE`
- `RUN: %env_asan_opts=print_summary=false not %run %t 2>&1 | FileCheck %s --check-prefix=MISSING`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
