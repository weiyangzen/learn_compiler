# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/dll_heap_allocation.cpp

## Purpose
Check that ASan does not fail when releasing allocations that occurred within an uninstrumented DLL.

## Important APIs/Data Structures
Primary local definitions: `DllMain`, `main`. Important runtime/library calls and hooks: `malloc`, `free`, `new`, `printf`. Compile-time roles or feature flags: `HEAP_LIBRARY`.

## Control Flow
Conditional compilation switches roles through `HEAP_LIBRARY`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `DllMain`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`, `ERROR`.

## Dependencies
C/C++ dependencies include `<memory>`, `<windows.h>`, `<cstdio>`, `<memory>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with shared library and dynamic loader integration, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `ERROR`.

## Source Evidence
- RUN directives: 4; first directive: `%clang_cl %LD %s %Fe%t.dll -DHEAP_LIBRARY %MD \`
- Representative checks: `myglobal: 42`, `ERROR: AddressSanitizer: attempting free on address which was not malloc()-ed`
