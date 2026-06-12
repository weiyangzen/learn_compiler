# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/heapalloc_transfer.cpp

## Purpose
This Windows AddressSanitizer test exercises `heapalloc_transfer.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `realloc`, `HeapAlloc`, `HeapReAlloc`, `GetProcessHeap`, `printf`, `__sanitizer`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`, `Success`.

## Dependencies
C/C++ dependencies include `"sanitizer\allocator_interface.h"`, `<cassert>`, `<stdio.h>`, `<windows.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`. unsupported configurations are `asan-64-bits`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with Windows heap/Rtl allocator interception, signal/exception handling, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `Success`. UNSUPPORTED gates: `asan-64-bits`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %s -o%t`
- Representative checks: `assert`, `AddressSanitizer`, `Success`
