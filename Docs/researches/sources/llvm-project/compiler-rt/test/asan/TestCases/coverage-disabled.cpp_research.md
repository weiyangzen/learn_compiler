# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/coverage-disabled.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on sanitizer coverage interaction with ASan.

Source notes/comments that clarify intent:
- Test that no data is collected without a runtime flag.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Lit metadata: RUN=5, UNSUPPORTED=1.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.

## Test/Build Signals
- `RUN: rm -rf %t-dir`
- `RUN: mkdir -p %t-dir`
- `RUN: %clangxx_asan -fsanitize-coverage=func,trace-pc-guard %s -o %t`
- `RUN: %env_asan_opts=coverage_direct=0:coverage_dir='"%t-dir"':verbosity=1 %run %t`
- `RUN: not %sancov print %t-dir/*.sancov 2>&1`
- `UNSUPPORTED: android`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
