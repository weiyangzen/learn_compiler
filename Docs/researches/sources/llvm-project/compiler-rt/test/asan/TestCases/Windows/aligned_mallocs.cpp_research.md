# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/aligned_mallocs.cpp

## Purpose
This Windows AddressSanitizer test exercises `aligned_mallocs.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `_aligned_malloc`, `_aligned_free`. Compile-time roles or feature flags: `__MINGW32__`.

## Control Flow
Conditional compilation switches roles through `__MINGW32__`. Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case.

## Dependencies
C/C++ dependencies include `<windows.h>`. lit dependencies include `%clang_cl_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with allocation/deallocation diagnostics, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
2 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
