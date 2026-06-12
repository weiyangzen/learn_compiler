# Research: sources/llvm-project/compiler-rt/test/msan/use-after-free.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/use-after-free.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `use-after-free.cpp` / use after free, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `p`.

External C/C++/POSIX APIs under test: `malloc`, `free`.

Headers show dependencies on `stdlib.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x1, often matching separate `RUN` macro variants. The lit flow has 16 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `stdlib.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 %s -o %t && not %run %t >%t.out 2>&1; RUN: FileCheck %s < %t.out; RUN: %clangxx_msan -O1 %s -o %t && not %run %t >%t.out 2>&1; ... (16 total).

FileCheck/diagnostic anchors include 5 annotated expectation line(s), covering prefixes or messages such as: CHECK: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK: {{#0 0x.* in main .*use-after-free.cpp:}}[[@LINE-3]]; CHECK-ORIGINS: Uninitialized value was created by a heap deallocation; CHECK-ORIGINS: {{#0 0x.* in .*free}}; CHECK-ORIGINS: {{#1 0x.* in main .*use-after-free.cpp:}}[[@LINE-9]].

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
