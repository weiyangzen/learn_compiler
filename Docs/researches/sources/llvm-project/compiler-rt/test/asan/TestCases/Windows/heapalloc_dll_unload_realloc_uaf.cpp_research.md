# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/heapalloc_dll_unload_realloc_uaf.cpp

## Purpose
This Windows AddressSanitizer test exercises `heapalloc_dll_unload_realloc_uaf.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`, `DllMain`. Important runtime/library calls and hooks: `HeapAlloc`, `HeapFree`, `HeapReAlloc`, `GetProcessHeap`, `FreeLibrary`, `fprintf`. Compile-time roles or feature flags: `EXE`, `DLL`.

## Control Flow
Conditional compilation switches roles through `EXE`, `DLL`. The lit script builds one or more shared-library/DLL variants and an executable host. Execution enters `main`, `DllMain`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<windows.h>`, `<cassert>`, `<stdio.h>`, `<windows.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`. requires `asan-dynamic-runtime`, `asan-32-bits`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with Windows heap/Rtl allocator interception, shared library and dynamic loader integration, threading and TLS state, allocation/deallocation diagnostics, FORTIFY and printf-family interception, Windows ASan runtime behavior. Shared object construction is part of the integration surface, so loader order and exported symbols matter.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`. REQUIRES gates: `asan-dynamic-runtime`, `asan-32-bits`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_cl_asan %LD %Od -DDLL %s %Fe%t.dll`
- Representative checks: `in DLL(reason=1)`, `in DLL(reason=0)`, `AddressSanitizer: nested bug in the same thread, aborting.`
