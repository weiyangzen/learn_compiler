# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/intercept_strdup.cpp

## Purpose
This Windows AddressSanitizer test exercises `intercept_strdup.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `printf`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `heap-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<string.h>`, `<malloc.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with ASan/libc interceptor dispatch, threading and TLS state, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-buffer-overflow`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `H3llo`, `AddressSanitizer: heap-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`, `WRITE of size 1 at [[ADDR]] thread T0`, `{{#0 .* main .*}}intercept_strdup.cpp:[[@LINE-3]]`, `[[ADDR]] is located 1 bytes before 6-byte region`
