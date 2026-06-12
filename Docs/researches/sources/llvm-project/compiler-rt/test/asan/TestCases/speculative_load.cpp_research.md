# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/speculative_load.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on public sanitizer interface calls; observable calls such as __asan_poison_memory_region, __asan_unpoison_memory_region.

Source notes/comments that clarify intent:
- Verifies that speculative loads from unions do not happen under asan.
- MSVC doesn't support GCC style inline assembly

## Important APIs/Data Structures
Key local definitions observed in the source:
- `S`
- `side_effect`
- `main`
Types declared in the file:
- `S`
- `_long`
- `_short`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_poison_memory_region`
- `__asan_unpoison_memory_region`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `sanitizer/asan_interface.h`.
- Lit metadata: RUN=4, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `MSVC`, `GCC`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && %run %t 2>&1`
- `RUN: %clangxx_asan -O1 %s -o %t && %run %t 2>&1`
- `RUN: %clangxx_asan -O2 %s -o %t && %run %t 2>&1`
- `RUN: %clangxx_asan -O3 %s -o %t && %run %t 2>&1`
- `UNSUPPORTED: msvc`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
