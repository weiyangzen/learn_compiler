# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/global_dead_strip.c

## Purpose
This Windows AddressSanitizer test exercises `global_dead_strip.c` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`.

## Dependencies
C/C++ dependencies include `<stdio.h>`. lit dependencies include `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
6 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 6; first directive: `%clang_cl_nocxx_asan %Gw %Od %s %Fe%t.exe`
