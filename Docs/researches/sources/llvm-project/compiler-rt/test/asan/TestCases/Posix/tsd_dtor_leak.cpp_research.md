# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/tsd_dtor_leak.cpp

## Purpose
Regression test for a leak in tsd:

## Important APIs/Data Structures
Primary local definitions: `Dtor`, `main`. Important runtime/library calls and hooks: `malloc`, `free`, `new`, `pthread_create`, `pthread_join`, `pthread_key_create`, `pthread_setspecific`, `fprintf`, `__sanitizer`.

## Control Flow
Execution enters `Dtor`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<assert.h>`, `<sanitizer/allocator_interface.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with LeakSanitizer behavior under ASan, allocator quarantine sizing, threading and TLS state, allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. XFAIL markers: `x86_64-netbsd`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O1 %s -pthread -o %t`
