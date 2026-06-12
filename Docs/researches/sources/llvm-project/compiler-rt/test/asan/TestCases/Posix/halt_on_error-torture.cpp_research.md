# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/halt_on_error-torture.cpp

## Purpose
Stress test recovery mode with many threads.

## Important APIs/Data Structures
Primary local definitions: `random_delay`, `main`. Important runtime/library calls and hooks: `new`, `delete`, `pthread_create`, `pthread_join`, `printf`, `fprintf`, `__asan`, `__asan_poison_memory_region`.

## Control Flow
Execution enters `random_delay`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`, `use-after-poison`, `ERROR`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<stdlib.h>`, `<pthread.h>`, `<time.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clangxx_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, allocation/deallocation diagnostics, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
10 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `use-after-poison`, `ERROR`.

## Source Evidence
- RUN directives: 10; first directive: `%clangxx_asan -fsanitize-recover=address -pthread %s -o %t`
- Representative checks: `ERROR: AddressSanitizer: use-after-poison`, `All threads terminated`
