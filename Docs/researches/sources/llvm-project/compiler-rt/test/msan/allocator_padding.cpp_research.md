# Research: sources/llvm-project/compiler-rt/test/msan/allocator_padding.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/allocator_padding.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `allocator_padding.cpp` / allocator padding, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `index`.

External C/C++/POSIX APIs under test: `malloc`, `calloc`, `free`.

Headers show dependencies on `assert.h`, `stdio.h`, `stdlib.h`.

Preprocessor feature switches/macros include `USE_CALLOC`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, #ifdef x1, if ( x1, often matching separate `RUN` macro variants. The lit flow has 36 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `stdio.h`, `stdlib.h`.

literal test flags/substitutions: `%clang`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clang_msan -fsanitize-memory-track-origins=1 %s -o %t && not %run %t 0 2>&1 \; RUN:     | FileCheck %s --check-prefixes=CHECK,ORIGIN-ALLOC; RUN: %clang_msan -fsanitize-memory-track-origins=2 %s -o %t && not %run %t 0 2>&1 \; ... (36 total).

FileCheck/diagnostic anchors include 4 annotated expectation line(s), covering prefixes or messages such as: CHECK: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK: {{#0 0x.* in main .*allocator_padding.cpp:}}[[@LINE-2]]; ORIGIN-ALLOC: Uninitialized value was created by a heap allocation; ORIGIN-ALLOC-PADDING: Uninitialized value is outside of heap allocation.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%run`, `FileCheck`, `not %run`.
