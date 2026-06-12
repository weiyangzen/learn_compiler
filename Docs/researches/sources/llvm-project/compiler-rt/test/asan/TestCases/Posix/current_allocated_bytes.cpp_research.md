# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/current_allocated_bytes.cpp

## Purpose
This POSIX AddressSanitizer test exercises `current_allocated_bytes.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `allocate`, `check_stats`, `main`. Important runtime/library calls and hooks: `malloc`, `free`, `pthread_create`, `pthread_join`, `printf`, `__sanitizer`.

## Control Flow
Execution enters `allocate`, `check_stats`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `Success`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<pthread.h>`, `<sanitizer/allocator_interface.h>`, `<stdio.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `%run`. requires `stable-runtime`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. REQUIRES gates: `stable-runtime`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O0 %s -pthread -o %t && %run %t`
