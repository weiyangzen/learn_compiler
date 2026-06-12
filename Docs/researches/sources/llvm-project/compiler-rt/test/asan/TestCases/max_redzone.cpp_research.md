# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/max_redzone.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on public sanitizer interface calls; observable calls such as atoi, __sanitizer_get_heap_size, malloc, free.

Source notes/comments that clarify intent:
- Test max_redzone runtime option.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `atoi`
- `__sanitizer_get_heap_size`
- `malloc`
- `free`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `stdio.h`, `stdlib.h`, `stdint.h`, `sanitizer/allocator_interface.h`.
- Lit metadata: RUN=4.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && %env_asan_opts=max_redzone=32 %run %t 0 2>&1`
- `RUN: %clangxx_asan -O0 %s -o %t && %run %t 1 2>&1`
- `RUN: %clangxx_asan -O3 %s -o %t && %env_asan_opts=max_redzone=32 %run %t 0 2>&1`
- `RUN: %clangxx_asan -O3 %s -o %t && %run %t 1 2>&1`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
