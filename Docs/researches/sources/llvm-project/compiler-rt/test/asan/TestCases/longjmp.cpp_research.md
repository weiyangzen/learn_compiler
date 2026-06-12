# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/longjmp.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on public sanitizer interface calls; observable calls such as fprintf, __asan_address_is_poisoned, assert.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Runtime, libc, platform, or sanitizer APIs used:
- `fprintf`
- `__asan_address_is_poisoned`
- `assert`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `assert.h`, `setjmp.h`, `stdio.h`, `sanitizer/asan_interface.h`.
- Lit metadata: RUN=1.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.

## Risks
- The main risk is accidental drift between the intended sanitizer scenario and the build/run directives that make lit observe it.

## Test/Build Signals
- `RUN: %clangxx_asan -fsanitize-address-use-after-return=never -O %s -o %t && %run %t`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
