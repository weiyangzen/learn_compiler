# Research: sources/llvm-project/compiler-rt/test/msan/msan_copy_shadow.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/msan_copy_shadow.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `msan_copy_shadow.cpp` / msan copy shadow, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Sanitizer/runtime APIs exercised: `__msan_copy_shadow`, `__msan_unpoison`, `__msan_test_shadow`, `__msan_check_mem_is_initialized`.

External C/C++/POSIX APIs under test: `memset`.

Headers show dependencies on `assert.h`, `string.h`, `sanitizer/msan_interface.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `string.h`, `sanitizer/msan_interface.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-memory-track-origins=0 -O0 %s -o %t && not %run %t 2>&1; RUN: %clangxx_msan -fsanitize-memory-track-origins=2 -O0 %s -o %t && not %run %t 2>&1 | FileCheck --check-prefix=CHECK --check-prefix=CHECK-%short-stack %s.

FileCheck/diagnostic anchors include 7 annotated expectation line(s), covering prefixes or messages such as: CHECK: use-of-uninitialized-value; CHECK:   {{in main.*msan_copy_shadow.cpp:}}[[@LINE-2]]; CHECK: Uninitialized value was stored to memory at; CHECK-FULL-STACK:   {{in main.*msan_copy_shadow.cpp:}}[[@LINE-8]]; CHECK-SHORT-STACK:   {{in __msan_copy_shadow .*msan_interceptors.cpp:}}; ... .

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
