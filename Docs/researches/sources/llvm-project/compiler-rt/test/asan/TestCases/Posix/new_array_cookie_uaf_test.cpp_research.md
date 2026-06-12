# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/new_array_cookie_uaf_test.cpp

## Purpose
Poisoning C++ array redzones is not implemented on arm

## Important APIs/Data Structures
Primary local definitions: `Delete`, `Write42ToCookie`, `main`, `C`. Important runtime/library calls and hooks: `free`, `new`, `delete`, `fprintf`.

## Control Flow
Execution enters `Delete`, `Write42ToCookie`, `main`, `C`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `double-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<stdlib.h>`, `<assert.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `asan-64-bits`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. REQUIRES gates: `asan-64-bits`. UNSUPPORTED gates: `ios`. XFAIL markers: `target=arm{{.*}}`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan -O3 %s -o %t`
