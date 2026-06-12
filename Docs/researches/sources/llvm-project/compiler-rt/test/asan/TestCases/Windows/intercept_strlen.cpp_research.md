# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/intercept_strlen.cpp

## Purpose
This Windows AddressSanitizer test exercises `intercept_strlen.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `strlen`, `printf`.

## Control Flow
Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<string.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with ASan/libc interceptor dispatch, threading and TLS state, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `Initial test OK`, `AddressSanitizer: stack-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`, `READ of size {{[0-9]+}} at [[ADDR]] thread T0`, `strlen`, `main {{.*}}intercept_strlen.cpp:[[@LINE-5]]`
