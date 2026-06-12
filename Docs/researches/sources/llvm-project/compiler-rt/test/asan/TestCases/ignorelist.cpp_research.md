# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/ignorelist.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario.

Source notes/comments that clarify intent:
- Test the ignorelist functionality of ASan
- badGlobal is accessed improperly, but we ignorelisted it. Align
- it to make sure memory past the end of badGlobal will be in
- the same page.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `readBadGlobal`
- `brokenFunction`
- `main`

## Control Flow
The lit harness has 8 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result.

## Dependencies
- Headers: `defines.h`.
- Lit metadata: RUN=8, XFAIL=1.
- Compile-time symbols/macros observed: `ATTRIBUTE_ALIGNED`, `BOOM`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.

## Test/Build Signals
- `RUN: echo "fun:*brokenFunction*" > %tmp`
- `RUN: echo "global:*badGlobal*" >> %tmp`
- `RUN: echo "src:*ignorelist-extra.cpp" >> %tmp`
- `RUN: %clangxx_asan -fsanitize-ignorelist=%tmp -O0 %s -o %t \`
- `RUN: %p/Helpers/ignorelist-extra.cpp && %run %t 2>&1`
- `RUN: %clangxx_asan -fsanitize-ignorelist=%tmp -O1 %s -o %t \`
- `RUN: %clangxx_asan -fsanitize-ignorelist=%tmp -O2 %s -o %t \`
- `RUN: %clangxx_asan -fsanitize-ignorelist=%tmp -O3 %s -o %t \`
- `XFAIL: msvc`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
