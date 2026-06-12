# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/alloc_dealloc_mismatch.cpp

## Purpose
It is expected that ASAN_OPTS will override the value set through the user function.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `delete`, `printf`, `__asan`. Compile-time roles or feature flags: `USER_FUNCTION`.

## Control Flow
Conditional compilation switches roles through `USER_FUNCTION`. Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`, `Success`.

## Dependencies
C/C++ dependencies include `<cstdio>`, `<cstdlib>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
6 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 6; first directive: `%clangxx_asan -O0 %s -o %t`
