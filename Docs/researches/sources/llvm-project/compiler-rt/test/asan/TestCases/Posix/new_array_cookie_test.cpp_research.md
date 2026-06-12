# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/new_array_cookie_test.cpp

## Purpose
Poisoning C++ array redzones is not implemented on arm

## Important APIs/Data Structures
Primary local definitions: `main`, `C`. Important runtime/library calls and hooks: `new`, `delete`, `fprintf`.

## Control Flow
Execution enters `main`, `C`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `asan-64-bits`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-buffer-overflow`, `AddressSanitizer`. REQUIRES gates: `asan-64-bits`. UNSUPPORTED gates: `ios`. XFAIL markers: `target=arm{{.*}}`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O3 %s -o %t`
- Representative checks: `AddressSanitizer: heap-buffer-overflow`, `in main {{.*}}new_array_cookie_test.cpp:[[@LINE-2]]`, `is located 0 bytes inside of 12-byte region`
