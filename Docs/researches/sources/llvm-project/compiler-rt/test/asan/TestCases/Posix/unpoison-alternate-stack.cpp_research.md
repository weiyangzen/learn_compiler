# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/unpoison-alternate-stack.cpp

## Purpose
Tests that __asan_handle_no_return properly unpoisons the signal alternate stack. Don't optimize, otherwise the variables which create redzones might be dropped.

## Important APIs/Data Structures
Primary local definitions: `testOnCurrentStack`, `isOnSignalStack`, `signalHandler`, `setSignalAlternateStack`, `main`, `TestContext`. Important runtime/library calls and hooks: `new`, `mmap`, `munmap`, `pthread_create`, `pthread_join`, `pthread_attr_init`, `signal`, `sigaction`, `sigaltstack`, `raise`, `longjmp`, `setjmp`, `__asan`, `__asan_address_is_poisoned`.

## Control Flow
Execution enters `testOnCurrentStack`, `isOnSignalStack`, `signalHandler`, `setSignalAlternateStack`, `main`, and 1 more. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread. Signal or non-local-control-flow handling is part of the exercised path.

## Dependencies
C/C++ dependencies include `<algorithm>`, `<cassert>`, `<cerrno>`, `<csetjmp>`, `<cstdint>`, `<cstdio>`, `<cstdlib>`, `<cstring>`, `<limits.h>`, `<pthread.h>`, `<signal.h>`, `<sys/mman.h>`, and 2 more. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, POSIX ASan runtime behavior.

## Risks
Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; Allocator and virtual-memory assumptions depend on OS limits and ASan shadow mapping; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
2 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -fexceptions -O0 %s -o %t -pthread`
