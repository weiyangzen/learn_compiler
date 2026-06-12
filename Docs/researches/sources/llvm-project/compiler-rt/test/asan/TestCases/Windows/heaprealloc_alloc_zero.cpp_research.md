# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/heaprealloc_alloc_zero.cpp

## Purpose
This Windows AddressSanitizer test exercises `heaprealloc_alloc_zero.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `realloc`, `free`, `HeapAlloc`, `HeapFree`, `HeapReAlloc`, `GetProcessHeap`, `write`, `__sanitizer`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-buffer-overflow`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<cassert>`, `<iostream>`, `<sanitizer/allocator_interface.h>`, `<windows.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with ASan/libc interceptor dispatch, Windows heap/Rtl allocator interception, allocation/deallocation diagnostics, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-buffer-overflow`, `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %MT -o %t %s`
- Representative checks: `allocated!`, `heap-buffer-overflow`, `AddressSanitizer`, `HeapAlloc size failure!`
