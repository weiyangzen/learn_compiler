# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/readv.cpp

## Purpose
Test the readv() interceptor.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `readv`. Compile-time roles or feature flags: `POSITIVE`.

## Control Flow
Conditional compilation switches roles through `POSITIVE`. Execution enters `main`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<fcntl.h>`, `<sys/uio.h>`, `<time.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with ASan/libc interceptor dispatch, POSIX ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `WRITE of size 5 at`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O0 %s -o %t && %run %t`
- Representative checks: `WRITE of size 5 at`
