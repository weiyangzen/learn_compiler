# Research: sources/llvm-project/compiler-rt/test/msan/print_stats.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/print_stats.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `print_stats.cpp` / print stats, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `x`, `p`.

Headers show dependencies on `stdio.h`.

Preprocessor feature switches/macros include `POSITIVE`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, #ifdef x1, often matching separate `RUN` macro variants. The lit flow has 17 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `stdio.h`.

literal test flags/substitutions: `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-memory-track-origins=2 -g %s -o %t; RUN: %run %t 2>&1 | \; RUN:   FileCheck --check-prefixes=CHECK,CHECK-NOSTATS %s; ... (17 total).

FileCheck/diagnostic anchors include 10 annotated expectation line(s), covering prefixes or messages such as: CHECK: TEST; CHECK-STATS: Unique heap origins:; CHECK-STATS: Stack depot allocated bytes:; CHECK-STATS: Unique origin histories:; CHECK-STATS: History depot allocated bytes:; ... .

Relevant compiler/runtime knobs visible in the file include `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
