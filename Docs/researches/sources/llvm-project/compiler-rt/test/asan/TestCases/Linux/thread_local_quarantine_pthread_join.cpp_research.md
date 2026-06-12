# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/thread_local_quarantine_pthread_join.cpp

## Purpose
Test how creating and joining a lot of threads making only a few allocations each affect total quarantine (and overall heap) size.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `new`, `delete`, `pthread_create`, `pthread_join`, `memset`, `fprintf`, `__sanitizer`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sanitizer/allocator_interface.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with LeakSanitizer behavior under ASan, allocator quarantine sizing, threading and TLS state, allocation/deallocation diagnostics, FORTIFY and printf-family interception, virtual memory and shadow mapping.

## Risks
Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `Heap growth is within limits`.

## Source Evidence
- RUN directives: 3; first directive: `%clangxx_asan  %s -o %t`
- Representative checks: `Heap growth is within limits`
