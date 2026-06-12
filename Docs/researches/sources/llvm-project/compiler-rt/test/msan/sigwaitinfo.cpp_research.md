# Research: sources/llvm-project/compiler-rt/test/msan/sigwaitinfo.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/sigwaitinfo.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `sigwaitinfo.cpp` / sigwaitinfo, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `test_sigwaitinfo`, `main`.

Notable globals or test data: `s`, `info`, `res`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`.

External C/C++/POSIX APIs under test: `fork`, `sigwaitinfo`.

Headers show dependencies on `assert.h`, `sanitizer/msan_interface.h`, `signal.h`, `sys/time.h`, `unistd.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x1, often matching separate `RUN` macro variants. The lit flow has 1 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `sanitizer/msan_interface.h`, `signal.h`, `sys/time.h`, `unistd.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -std=c++11 -O0 -g %s -o %t && %run %t.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
