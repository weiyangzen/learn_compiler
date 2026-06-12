# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/crash_read_write.cpp

## Purpose
This Windows AddressSanitizer test exercises `crash_read_write.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `Read`, `Write`, `main`. Important runtime/library calls and hooks: `signal`, `write`, `printf`.

## Control Flow
Execution enters `Read`, `Write`, `main`. Signal or non-local-control-flow handling is part of the exercised path. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `"../defines.h"`, `<stdio.h>`, `<windows.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with signal/exception handling, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -std=c++11 -O0 %s -o %t`
