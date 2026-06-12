# Research: sources/llvm-project/compiler-rt/test/msan/dso-origin.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/dso-origin.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `dso-origin.cpp` / dso origin, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `my_access`, `main`.

Notable globals or test data: `tmp`, `x`.

External C/C++/POSIX APIs under test: `malloc`.

Headers show dependencies on `stdlib.h`.

Preprocessor feature switches/macros include `BUILD_SO`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, #ifdef x1, if ( x1, often matching separate `RUN` macro variants. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `stdlib.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-memory-track-origins -O0 %s -DBUILD_SO -fPIC -shared -o %t-so.so; RUN: %clangxx_msan -O0 %s %t-so.so -o %t && not %run %t 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 8 annotated expectation line(s), covering prefixes or messages such as: CHECK: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK: {{#0 0x.* in my_access .*dso-origin.cpp:}}; CHECK: {{#1 0x.* in main .*dso-origin.cpp:}}[[@LINE-5]]; CHECK: Uninitialized value was created by a heap allocation; CHECK: {{#0 0x.* in .*malloc}}; ... .

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
