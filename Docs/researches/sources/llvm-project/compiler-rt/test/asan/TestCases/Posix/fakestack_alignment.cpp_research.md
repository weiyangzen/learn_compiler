# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/fakestack_alignment.cpp

## Purpose
Regression test 1: When the stack size is 1<<16, SizeRequiredForFlags(16) == 2KB. This forces FakeStack's GetFrame() out of alignment if the FakeStack isn't padded. Regression test 2: Check that the FakeStack frame is aligned, beyond the typical 4KB page

## Important APIs/Data Structures
Primary local definitions: `main`, `alignas`. Important runtime/library calls and hooks: `pthread_create`, `pthread_join`, `pthread_attr_init`, `printf`. Compile-time roles or feature flags: `THREAD_STACK_SIZE`, `ALIGNMENT`, `THREAD_COUNT`.

## Control Flow
Conditional compilation switches roles through `THREAD_STACK_SIZE`, `ALIGNMENT`, `THREAD_COUNT`. Execution enters `main`, `alignas`. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<pthread.h>`, `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`. lit dependencies include `%clangxx_asan`, `%run`. unsupported configurations are `android`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
9 RUN directive(s) compile or execute the test. UNSUPPORTED gates: `android`.

## Source Evidence
- RUN directives: 9; first directive: `%clangxx_asan -pthread -fsanitize-address-use-after-return=always -O0 -DALIGNMENT=4096  -DTHREAD_COUNT=1 -DTHREAD_STACK_SIZE=65536 %s -o %t && %run %t 2>&1`
