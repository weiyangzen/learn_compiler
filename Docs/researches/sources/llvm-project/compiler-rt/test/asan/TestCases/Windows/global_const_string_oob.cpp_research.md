# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/global_const_string_oob.cpp

## Purpose
This Windows AddressSanitizer test exercises `global_const_string_oob.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `printf`.

## Control Flow
Execution enters `main`. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `global-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<windows.h>`, `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with threading and TLS state, FORTIFY and printf-family interception, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `global-buffer-overflow`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `Boo`, `AddressSanitizer: global-buffer-overflow on address [[ADDR:0x[0-9a-f]+]]`, `READ of size 1 at [[ADDR]] thread T0`, `{{#0 .* main .*global_const_string_oob.cpp:}}[[@LINE-5]]`, `[[ADDR]] is located 5 bytes after global variable [[STR:.*]] defined in {{'.*global_const_string_oob.cpp.*}} of size 11`
