# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/allocator_may_return_null_limits.cpp

## Purpose
This Windows AddressSanitizer test exercises `allocator_may_return_null_limits.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `printf`, `__asan`. Compile-time roles or feature flags: `USER_FUNCTION`.

## Control Flow
Conditional compilation switches roles through `USER_FUNCTION`. Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `Success`.

## Dependencies
C/C++ dependencies include `<cstdint>`, `<cstdio>`, `<cstdlib>`, `<limits>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `exceeds maximum supported size`, `ABORT`.

## Source Evidence
- RUN directives: 5; first directive: `%clangxx_asan -O0 %s -o %t`
- Representative checks: `exceeds maximum supported size`, `ABORT`
