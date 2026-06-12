# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/bcmp_test.cpp

## Purpose
This POSIX AddressSanitizer test exercises `bcmp_test.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `bcmp`.

## Control Flow
Execution enters `main`. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<string.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `compiler-rt-optimized, (linux && !android) || openbsd || freebsd || netbsd`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`. REQUIRES gates: `compiler-rt-optimized, (linux && !android) || openbsd || freebsd || netbsd`. XFAIL markers: `darwin`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `AddressSanitizer: stack-buffer-overflow`, `{{#[0-9]+ .*bcmp}}`, `{{#[0-9]+ .*main}}`
