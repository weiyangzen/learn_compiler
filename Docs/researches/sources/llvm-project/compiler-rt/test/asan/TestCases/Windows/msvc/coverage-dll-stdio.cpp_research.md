# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/coverage-dll-stdio.cpp

## Purpose
Test that coverage and MSVC CRT stdio work from a DLL. This ensures that the __local_stdio_printf_options function isn't instrumented for coverage.

## Important APIs/Data Structures
Primary local definitions: `test_function`. Important runtime/library calls and hooks: `printf`.

## Control Flow
Execution enters `test_function`. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with sanitizer coverage output, shared library and dynamic loader integration, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `hello world`.

## Source Evidence
- RUN directives: 4; first directive: `rm -rf %t && mkdir %t && cd %t`
- Representative checks: `hello world`
