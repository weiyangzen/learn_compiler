# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/bind_io_completion_callback.cpp

## Purpose
Make sure we can throw exceptions from work items executed via BindIoCompletionCallback.

## Important APIs/Data Structures
Primary local definitions: `Throw`, `ThrowAndCatch`, `completion_callback`, `main`. Important runtime/library calls and hooks: `WaitForSingleObject`, `BindIoCompletionCallback`, `fprintf`.

## Control Flow
Execution enters `Throw`, `ThrowAndCatch`, `completion_callback`, `main`. FileCheck expects `ERROR`.

## Dependencies
C/C++ dependencies include `<windows.h>`, `<stdio.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with signal/exception handling, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `Throw`, `Catch`, `Done!`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan %s -o %t.exe`
- Representative checks: `Throw`, `Catch`, `Done!`
