# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/interception_test.cpp

## Purpose
ASan interceptor can be accessed with __interceptor_ prefix.

## Important APIs/Data Structures
Primary local definitions: `strtol`, `main`. Important runtime/library calls and hooks: `malloc`, `free`, `fprintf`, `__interceptor`.

## Control Flow
Execution enters `strtol`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`.

## Dependencies
C/C++ dependencies include `<stdlib.h>`, `<stdio.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Linux-specific ASan runtime behavior, expected sanitizer report classification.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `my_strtol_interceptor`, `heap-use-after-free`
