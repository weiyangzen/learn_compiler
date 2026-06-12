# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/global-demangle.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on global variable poisoning, symbolization, and initialization diagnostics.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
Types declared in the file:
- `YYY`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Lit metadata: RUN=1.
- Compile-time symbols/macros observed: `XXX`, `YYY`, `ZZZ`, `BOOM`, `READ`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.

## Risks
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.

## Test/Build Signals
- `RUN: %clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- FileCheck expectations include: `CHECK: {{READ of size 1 at 0x.*}}`; `CHECK: {{0x.* is located 2 bytes after global variable}}`; `CHECK: '{{.*}}XXX::YYY::ZZZ{{.*}}' {{.*}} of size 4`; `CHECK: '{{.*}}XXX::YYY::ZZZ{{.*}}' is ascii string 'abc'`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
