# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/heaprealloc.cpp

## Purpose
This Windows AddressSanitizer test exercises `heaprealloc.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `free`, `HeapAlloc`, `HeapReAlloc`, `GetProcessHeap`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. FileCheck expects `heap-use-after-free`, `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<windows.h>`. lit dependencies include `%clang_cl_asan`, `FileCheck`, `%run`. unsupported configurations are `asan-64-bits`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with Windows heap/Rtl allocator interception, threading and TLS state, allocation/deallocation diagnostics, Windows ASan runtime behavior, expected sanitizer report classification.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `heap-use-after-free`, `AddressSanitizer`. UNSUPPORTED gates: `asan-64-bits`.

## Source Evidence
- RUN directives: 2; first directive: `%clang_cl_asan %Od %s %Fe%t`
- Representative checks: `AddressSanitizer: heap-use-after-free on address [[ADDR:0x[0-9a-f]+]]`, `WRITE of size 1 at [[WRITE2:0x[0-9a-f]+]] thread T0`, `#0 {{0x[0-9a-f]+ in main.*}}:[[@LINE-3]]`
