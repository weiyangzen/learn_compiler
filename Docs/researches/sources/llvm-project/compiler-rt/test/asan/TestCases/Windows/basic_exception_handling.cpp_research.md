# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/basic_exception_handling.cpp

## Purpose
This test tests that declaring a parameter in a catch-block does not produce a false positive ASan error on Windows. This code is based on the repro in https://github.com/google/sanitizers/issues/749

## Important APIs/Data Structures
Primary local definitions: `throwInFunction`, `main`. Important runtime/library calls and hooks: `printf`.

## Control Flow
Execution enters `throwInFunction`, `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `Success`.

## Dependencies
C/C++ dependencies include `<cstdio>`, `<exception>`, `<stdexcept>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with signal/exception handling, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `Success`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan %s -o %t`
- Representative checks: `test1`, `test2`, `Success!`
