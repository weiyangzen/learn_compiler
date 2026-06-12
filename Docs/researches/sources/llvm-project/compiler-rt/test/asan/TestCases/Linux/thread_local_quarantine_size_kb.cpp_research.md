# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/thread_local_quarantine_size_kb.cpp

## Purpose
Test thread_local_quarantine_size_kb

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `delete`, `memset`, `fprintf`, `__sanitizer`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sanitizer/allocator_interface.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with allocator quarantine sizing, threading and TLS state, signal/exception handling, allocation/deallocation diagnostics, FORTIFY and printf-family interception, virtual memory and shadow mapping.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
7 RUN directive(s) compile or execute the test. FileCheck patterns assert `thread_local_quarantine_size_kb=64K`, `Heap growth is within limits`, `Heap growth is within limits`, `thread_local_quarantine_size_kb can be set to 0 only when quarantine_size_mb is set to 0`.

## Source Evidence
- RUN directives: 7; first directive: `%clangxx_asan  %s -o %t`
- Representative checks: `thread_local_quarantine_size_kb=64K`, `Heap growth is within limits`, `Heap growth is within limits`, `thread_local_quarantine_size_kb can be set to 0 only when quarantine_size_mb is set to 0`
