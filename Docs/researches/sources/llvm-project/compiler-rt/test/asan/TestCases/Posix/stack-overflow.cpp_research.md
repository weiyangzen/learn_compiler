# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/stack-overflow.cpp

## Purpose
Test ASan detection of stack-overflow condition. Issue #109771

## Important APIs/Data Structures
Primary local definitions: `recursive_func`, `LimitStackAndReexec`, `main`. Important runtime/library calls and hooks: `setrlimit`, `getrlimit`, `pthread_create`, `pthread_join`. Compile-time roles or feature flags: `THREAD`, `SMALL_FRAME`, `SAVE_ALL_THE_REGISTERS`.

## Control Flow
Conditional compilation switches roles through `THREAD`, `SMALL_FRAME`, `SAVE_ALL_THE_REGISTERS`. Execution enters `recursive_func`, `LimitStackAndReexec`, `main`. A child thread or process path exercises runtime state outside the initial thread. FileCheck expects `stack-overflow`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<stdlib.h>`, `<pthread.h>`, `<unistd.h>`, `<sys/time.h>`, `<sys/resource.h>`, `<sanitizer/asan_interface.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `stable-runtime`. unsupported configurations are `ios`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; Thread scheduling can expose races or timing-sensitive deadlocks; The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
13 RUN directive(s) compile or execute the test. FileCheck patterns assert `stack-overflow`. REQUIRES gates: `stable-runtime`. UNSUPPORTED gates: `ios`. XFAIL markers: `target={{sparc.*-.*-linux.*}}`.

## Source Evidence
- RUN directives: 13; first directive: `%clangxx_asan -O0 %s -DSMALL_FRAME -pthread -o %t && %env_asan_opts=use_sigaltstack=1 not %run %t 2>&1 | FileCheck %s`
- Representative checks: `{{stack-overflow on address 0x.* \(pc 0x.* bp 0x.* sp 0x.* T.*\)}}`
