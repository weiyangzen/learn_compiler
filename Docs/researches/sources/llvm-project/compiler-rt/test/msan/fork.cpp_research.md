# Research: sources/llvm-project/compiler-rt/test/msan/fork.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/fork.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `fork.cpp` / fork, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `copy_uninit_thread2`, `copy_uninit_thread1`, `child`, `test`, `main`.

Notable globals or test data: `done`, `x`, `v`, `kThreads`, `t`, `pid`, `p`, `kChildren`.

External C/C++/POSIX APIs under test: `write`, `pthread_create`, `fork`, `wait`.

Headers show dependencies on `pthread.h`, `unistd.h`, `stdio.h`, `stdlib.h`, `sys/types.h`, `sys/wait.h`, `sys/time.h`, `signal.h`, `errno.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x4, for ( x4, while ( x3, often matching separate `RUN` macro variants. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `pthread.h`, `unistd.h`, `stdio.h`, `stdlib.h`, `sys/types.h`, `sys/wait.h`, `sys/time.h`, `signal.h`, `errno.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.

Platform annotations: UNSUPPORTED: powerpc64-target-arch; UNSUPPORTED: powerpc64le-target-arch; UNSUPPORTED: target={{.*netbsd.*}}.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -std=c++11 -fsanitize-memory-track-origins=2 -g -O3 %s -o %t; RUN: env MSAN_OPTIONS=store_context_size=1000,origin_history_size=0,origin_history_per_stack_limit=0 %run %t 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 20 annotated expectation line(s), covering prefixes or messages such as: CHECK: done; CHECK: done; CHECK: done; CHECK: done; CHECK: done; ... .

The source declares gating annotations: UNSUPPORTED: powerpc64-target-arch; UNSUPPORTED: powerpc64le-target-arch; UNSUPPORTED: target={{.*netbsd.*}}.

Relevant compiler/runtime knobs visible in the file include `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.
