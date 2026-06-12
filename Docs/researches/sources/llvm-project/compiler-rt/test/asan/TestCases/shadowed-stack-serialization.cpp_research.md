# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/shadowed-stack-serialization.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on shadow memory mapping and poisoning behavior.

Source notes/comments that clarify intent:
- MSVC marks this as xfail because it doesn't generate the metadata to display the variable's location in source.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`

## Control Flow
The lit harness has 2 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Lit metadata: RUN=2, XFAIL=1.
- Compile-time symbols/macros observed: `MSVC`, `LINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- `XFAIL: msvc`
- FileCheck expectations include: `CHECK: {{.*}}) 'x' (line [[@LINE-2]])`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
