# Research: sources/llvm-project/compiler-rt/test/msan/sigaction.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/sigaction.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `sigaction.cpp` / sigaction, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `handler`, `action`, `main`.

Data structures/classes declared locally: `sigaction`.

Notable globals or test data: `T`, `H`, `sa`, `res`.

Sanitizer/runtime APIs exercised: `__msan_poison`.

External C/C++/POSIX APIs under test: `memset`, `sigaction`.

Headers show dependencies on `assert.h`, `signal.h`, `string.h`, `sys/time.h`, `unistd.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x5, often matching separate `RUN` macro variants. The lit flow has 8 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `signal.h`, `string.h`, `sys/time.h`, `unistd.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -std=c++11 -O0 -g %s -o %t; RUN: %run %t __; RUN: not %run %t A_ 2>&1 | FileCheck %s; ... (8 total).

FileCheck/diagnostic anchors include 1 annotated expectation line(s), covering prefixes or messages such as: CHECK: use-of-uninitialized-value.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
