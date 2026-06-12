# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_aligned_mallocs.cpp

## Purpose
This Windows AddressSanitizer test exercises `dll_aligned_mallocs.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `test_function`. Important runtime/library calls and hooks: `malloc`, `_aligned_malloc`, `_aligned_free`, `printf`. Compile-time roles or feature flags: `__MINGW32__`.

## Control Flow
Conditional compilation switches roles through `__MINGW32__`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `test_function`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<malloc.h>`, `<stdio.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `All ok`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %Od %p/dll_host.cpp %Fe%t`
- Representative checks: `All ok`
