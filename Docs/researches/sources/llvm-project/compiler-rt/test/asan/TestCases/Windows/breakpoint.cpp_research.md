# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/breakpoint.cpp

## Purpose
Test the error output from a breakpoint. Assertion-like macros often end in int3 on Windows.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`. FileCheck expects `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with signal/exception handling, Windows ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `before breakpoint`, `ERROR: AddressSanitizer: breakpoint on unknown address [[ADDR:0x[^ ]*]]`, `(pc [[ADDR]] {{.*}})`, `#0 {{.*}} in main {{.*}}breakpoint.cpp:{{.*}}`
