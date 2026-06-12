# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/coverage-and-lsan.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on sanitizer coverage interaction with ASan.

Source notes/comments that clarify intent:
- Make sure coverage is dumped even if there are reported leaks.
- FIXME: sancov paths not work with adb

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`

## Control Flow
The lit harness has 5 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Lit metadata: RUN=5, REQUIRES=1, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `FIXME`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -fsanitize-coverage=func,trace-pc-guard %s -o %t`
- `RUN: rm -rf %t-dir`
- `RUN: mkdir -p %t-dir`
- `RUN: %env_asan_opts=coverage=1:coverage_dir=%t-dir:verbosity=1 not %run %t 2>&1 | FileCheck %s`
- `RUN: %sancov print %t-dir/*.sancov 2>&1`
- `REQUIRES: leak-detection`
- `UNSUPPORTED: android`
- FileCheck expectations include: `CHECK: LeakSanitizer: detected memory leaks`; `CHECK: SanitizerCoverage: {{.*}}PCs written`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
