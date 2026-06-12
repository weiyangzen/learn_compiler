# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/halt_on_error-signals.c

## Purpose
Test interaction of Asan recovery mode with asynch signals. Collision will almost always get triggered but we still need to check the unlikely case:

## Important APIs/Data Structures
Primary local definitions: `random_delay`, `error`, `handler`, `main`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`, `signal`, `sigaction`, `memset`, `printf`, `fprintf`, `__asan`, `__asan_poison_memory_region`.

## Control Flow
Execution enters `random_delay`, `error`, `handler`, `main`. A child thread or process path exercises runtime state outside the initial thread. Signal or non-local-control-flow handling is part of the exercised path. A libc/interceptor call is made on an intentionally sensitive buffer or format path. FileCheck expects `AddressSanitizer`, `use-after-poison`.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<pthread.h>`, `<time.h>`, `<signal.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clang_asan`, `%run`, `FileCheck`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
3 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`, `use-after-poison`.

## Source Evidence
- RUN directives: 3; first directive: `%clang_asan -fsanitize-recover=address -pthread %s -o %t`
- Representative checks: `AddressSanitizer: nested bug in the same thread, aborting`, `AddressSanitizer: use-after-poison`, `All threads terminated`
