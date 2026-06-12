# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_global_dead_strip.c

## Purpose
This Windows AddressSanitizer test exercises `dll_global_dead_strip.c` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `test_function`.

## Control Flow
The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `test_function`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
7 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 7; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
