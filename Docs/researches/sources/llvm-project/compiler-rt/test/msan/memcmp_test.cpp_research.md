# Research: sources/llvm-project/compiler-rt/test/msan/memcmp_test.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/memcmp_test.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `memcmp_test.cpp` / memcmp test, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `a1`, `a2`, `res`.

External C/C++/POSIX APIs under test: `memcmp`.

Headers show dependencies on `string.h`, `stdio.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x1, for ( x1, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `string.h`, `stdio.h`.

literal test flags/substitutions: `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -O0 -g %s -o %t; RUN: not %run %t 2>&1 | FileCheck %s; RUN: env MSAN_OPTIONS=intercept_memcmp=0 %run %t.

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: CHECK: Uninitialized bytes in MemcmpInterceptorCommon at offset 3; CHECK: MemorySanitizer: use-of-uninitialized-value.

Relevant compiler/runtime knobs visible in the file include `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
