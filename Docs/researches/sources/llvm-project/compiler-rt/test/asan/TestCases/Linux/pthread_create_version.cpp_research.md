# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/pthread_create_version.cpp

## Purpose
Regression test for the versioned pthread_create interceptor on linux/i386. pthread_attr_init is not intercepted and binds to the new abi pthread_create is intercepted; dlsym always returns the oldest version. This results in a crash inside pthread_create in libc.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `malloc`, `free`, `new`, `pthread_create`, `pthread_join`, `pthread_attr_init`, `dlsym`.

## Control Flow
Execution enters `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case. A child thread or process path exercises runtime state outside the initial thread.

## Dependencies
C/C++ dependencies include `<pthread.h>`, `<stdlib.h>`. lit dependencies include `%clangxx_asan`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with ASan/libc interceptor dispatch, threading and TLS state, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, Linux-specific ASan runtime behavior.

## Risks
Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
1 RUN directive(s) compile or execute the test.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -std=c++11 -pthread %s -o %t && %run %t 2>&1`
