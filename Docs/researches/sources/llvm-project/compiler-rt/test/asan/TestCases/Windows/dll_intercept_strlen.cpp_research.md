# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_intercept_strlen.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_intercept_strlen.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `test_function`. Important runtime/library calls and hooks: `strlen`, `printf`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `test_function`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `stack-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<string.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with ASan/libc interceptor dispatch, shared library and dynamic loader integration, threading and TLS state, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-buffer-overflow`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `Initial test OK`, `AddressSanitizer: stack-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`, `READ of size {{[0-9]+}} at [[ADDR]] thread T0`, `{{#0 .*}}strlen`, `{{#1 .* test_function .*}}dll_intercept_strlen.cpp:[[@LINE-5]]`
