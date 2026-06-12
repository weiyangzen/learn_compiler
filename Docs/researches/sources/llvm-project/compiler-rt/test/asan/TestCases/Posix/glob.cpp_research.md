# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/glob.cpp

## Purpose
This POSIX AddressSanitizer test exercises `glob.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `strlen`, `printf`, `glob`.

## Control Flow
Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `PASS`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<glob.h>`, `<stdio.h>`, `<string.h>`, `<errno.h>`, `<string>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `PASS`. UNSUPPORTED gates: `ios`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O0 %s -o %t && %run %t %p 2>&1 | FileCheck %s`
- Representative checks: `PASS`
