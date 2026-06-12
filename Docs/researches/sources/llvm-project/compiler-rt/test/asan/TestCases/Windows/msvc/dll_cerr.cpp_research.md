# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/dll_cerr.cpp

## Purpose
Test that it works correctly even with ICF enabled.

## Important APIs/Data Structures
Primary local definitions: `test_function`. Important runtime/library calls and hooks: `memcpy`, `__asan`.

## Control Flow
Execution enters `test_function`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<iostream>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
5 RUN directive(s) compile or execute the test. FileCheck patterns assert `All ok`, `42`.

## Source Evidence
- RUN directives: 5; first directive: `%clang_cl_asan -Od %p/../dll_host.cpp -Fe%t`
- Representative checks: `All ok`, `42`
