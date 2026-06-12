# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/fake_stack_gc.cpp

## Purpose
Check that fake stack does not discard frames on the main stack, when GC is triggered from high alt stack. This test does not work on iOS simulator (https://github.com/llvm/llvm-project/issues/64942).

## Important APIs/Data Structures
Primary local definitions: `Fn`, `Handler`, `main`. Important runtime/library calls and hooks: `free`, `posix_memalign`, `pthread_create`, `pthread_join`, `pthread_attr_init`, `signal`, `sigaction`, `sigaltstack`, `fprintf`.

## Control Flow
Execution enters `Fn`, `Handler`, `main`. A child thread or process path exercises runtime state outside the initial thread. Signal or non-local-control-flow handling is part of the exercised path.

## Dependencies
C/C++ dependencies include `<algorithm>`, `<assert.h>`, `<csignal>`, `<cstdint>`, `<pthread.h>`, `<signal.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `iossim`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with threading and TLS state, signal/exception handling, allocation/deallocation diagnostics, stack poisoning/unpoisoning and unwinding, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; Thread scheduling can expose races or timing-sensitive deadlocks.

## Test/Build Signals
1 RUN directive(s) compile or execute the test. FileCheck patterns assert `SUCCESS`. UNSUPPORTED gates: `iossim`.

## Source Evidence
- RUN directives: 1; first directive: `%clangxx_asan -O0 -pthread %s -o %t && %env_asan_opts=use_sigaltstack=0 not --crash %run %t 2>&1 | FileCheck %s`
- Representative checks: `SUCCESS`
