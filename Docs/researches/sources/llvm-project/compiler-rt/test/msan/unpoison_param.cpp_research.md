# Research: sources/llvm-project/compiler-rt/test/msan/unpoison_param.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/unpoison_param.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `unpoison_param.cpp` / unpoison param, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `bar`, `foo`, `main`.

Notable globals or test data: `zero`, `y`.

Sanitizer/runtime APIs exercised: `__msan_unpoison_param`, `__msan_test_shadow`.

Headers show dependencies on `assert.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, if ( x3, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fno-sanitize=memory -c %s -o %t-main.o; RUN: %clangxx_msan -fno-sanitize-memory-param-retval %t-main.o %s -o %t; RUN: %run %t.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
