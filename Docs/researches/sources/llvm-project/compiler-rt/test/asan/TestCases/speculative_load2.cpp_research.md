# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/speculative_load2.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario.

Source notes/comments that clarify intent:
- Verifies that speculative loads from unions do not happen under asan.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Lit metadata: RUN=4.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.

## Risks
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && %run %t 2>&1`
- `RUN: %clangxx_asan -O1 %s -o %t && %run %t 2>&1`
- `RUN: %clangxx_asan -O2 %s -o %t && %run %t 2>&1`
- `RUN: %clangxx_asan -O3 %s -o %t && %run %t 2>&1`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
