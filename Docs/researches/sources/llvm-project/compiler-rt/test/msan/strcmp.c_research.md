# Research: sources/llvm-project/compiler-rt/test/msan/strcmp.c

## Purpose

`sources/llvm-project/compiler-rt/test/msan/strcmp.c` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `strcmp.c` / strcmp, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `undef`, `s1`, `s2`.

External C/C++/POSIX APIs under test: `strcmp`.

Headers show dependencies on `assert.h`, `stdlib.h`, `string.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `stdlib.h`, `string.h`.

literal test flags/substitutions: `MSAN_OPTIONS`, `%clang`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clang_msan %s -o %t; RUN: env MSAN_OPTIONS=intercept_strcmp=false %run %t 2>&1; RUN: env MSAN_OPTIONS=intercept_strcmp=true not %run %t 2>&1 | FileCheck %s; ... (4 total).

FileCheck/diagnostic anchors include 1 annotated expectation line(s), covering prefixes or messages such as: CHECK: {{.*WARNING: MemorySanitizer: use-of-uninitialized-value}}.

Relevant compiler/runtime knobs visible in the file include `MSAN_OPTIONS`, `%clang`, `%run`, `FileCheck`, `not %run`.
