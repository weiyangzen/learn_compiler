# Research: sources/llvm-project/compiler-rt/test/msan/unpoison_string.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/unpoison_string.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `unpoison_string.cpp` / unpoison string, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `s`.

Sanitizer/runtime APIs exercised: `__msan_poison`, `__msan_unpoison_string`, `__msan_test_shadow`.

External C/C++/POSIX APIs under test: `strlen`.

Headers show dependencies on `assert.h`, `string.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `string.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-memory-track-origins -O0 %s -o %t; RUN: %run %t; RUN: %clangxx_msan -fsanitize-memory-track-origins -O3 %s -o %t; ... (4 total).

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
