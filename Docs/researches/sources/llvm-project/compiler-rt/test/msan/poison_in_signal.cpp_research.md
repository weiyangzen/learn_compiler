# Research: sources/llvm-project/compiler-rt/test/msan/poison_in_signal.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/poison_in_signal.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `poison_in_signal.cpp` / poison in signal, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `~Tmp`, `Poison`, `handler`, `main`.

Data structures/classes declared locally: `Tmp`, `sigaction`.

Notable globals or test data: `n`, `buff`, `t`, `kThreads`, `th`, `sa`.

Sanitizer/runtime APIs exercised: `__msan_poison`.

External C/C++/POSIX APIs under test: `pthread_create`, `sigaction`, `pthread_join`.

Headers show dependencies on `assert.h`, `atomic`, `pthread.h`, `signal.h`, `sys/time.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through for ( x4, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `atomic`, `pthread.h`, `signal.h`, `sys/time.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -std=c++11 -O2 %s -o %t && %run %t; RUN: %clangxx_msan -fsanitize-memory-track-origins=2 -std=c++11 -O2 %s -o %t && %run %t; RUN: %clangxx_msan -fsanitize-memory-track-origins=2 -fsanitize-memory-use-after-dtor -std=c++11 -O2 %s -o %t && %run %t.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
