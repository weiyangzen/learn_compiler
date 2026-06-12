# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/allocators_sanity.cpp

## Purpose
This Windows AddressSanitizer test exercises `allocators_sanity.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `calloc`, `realloc`, `free`, `new`, `delete`, `printf`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<malloc.h>`, `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `All ok`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `All ok`
