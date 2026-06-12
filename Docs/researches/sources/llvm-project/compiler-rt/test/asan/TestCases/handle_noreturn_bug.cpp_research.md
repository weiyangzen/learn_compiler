# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/handle_noreturn_bug.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on public sanitizer interface calls; observable calls such as __asan_handle_no_return.

Source notes/comments that clarify intent:
- Regression test: __asan_handle_no_return should unpoison stack even with poison_heap=0.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_handle_no_return`

## Control Flow
The lit harness has 3 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `sanitizer/asan_interface.h`.
- Lit metadata: RUN=3.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.

## Risks
- The main risk is accidental drift between the intended sanitizer scenario and the build/run directives that make lit observe it.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: %env_asan_opts=detect_stack_use_after_return=0:poison_heap=1 %run %t`
- `RUN: %env_asan_opts=detect_stack_use_after_return=0:poison_heap=0 %run %t`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
