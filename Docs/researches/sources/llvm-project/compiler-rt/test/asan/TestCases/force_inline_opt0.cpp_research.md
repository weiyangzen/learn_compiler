# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/force_inline_opt0.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario.

Source notes/comments that clarify intent:
- This test checks that we are no instrumenting a memory access twice
- (before and after inlining)

## Important APIs/Data Structures
Key local definitions observed in the source:
- `foo`
- `main`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `defines.h`.
- Lit metadata: RUN=2.
- Compile-time symbols/macros observed: `MSVC`, `ATTRIBUTE_ALWAYS_INLINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.

## Risks
- The main risk is accidental drift between the intended sanitizer scenario and the build/run directives that make lit observe it.

## Test/Build Signals
- `RUN: %clangxx_asan -O1 %if MSVC %{ /Ob1 %} %s -o %t && %run %t`
- `RUN: %clangxx_asan -O0 %if MSVC %{ /Ob1 %} %s -o %t && %run %t`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
