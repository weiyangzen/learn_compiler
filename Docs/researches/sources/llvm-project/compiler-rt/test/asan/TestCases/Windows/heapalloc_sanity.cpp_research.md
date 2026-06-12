# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/heapalloc_sanity.cpp

## Purpose
This Windows AddressSanitizer test exercises `heapalloc_sanity.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `HeapAlloc`, `HeapFree`, `GetProcessHeap`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<windows.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with Windows heap/Rtl allocator interception, allocation/deallocation diagnostics, Windows ASan runtime behavior.

## Risks
Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `Okay`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `Okay`
