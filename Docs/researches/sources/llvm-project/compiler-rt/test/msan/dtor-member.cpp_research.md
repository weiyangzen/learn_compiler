# Research: sources/llvm-project/compiler-rt/test/msan/dtor-member.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/dtor-member.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `dtor-member.cpp` / dtor member, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `Simple`, `~Simple`, `main`.

Data structures/classes declared locally: `Simple`.

Notable globals or test data: `x_`, `buf`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`.

External C/C++/POSIX APIs under test: `new`.

Headers show dependencies on `sanitizer/msan_interface.h`, `assert.h`, `stdio.h`, `new`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x1, often matching separate `RUN` macro variants. The lit flow has 10 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `assert.h`, `stdio.h`, `new`.

literal test flags/substitutions: `-fsanitize=memory`, `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t >%t.out 2>&1; RUN: FileCheck %s < %t.out; RUN: %clangxx_msan %s -O1 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t >%t.out 2>&1; ... (10 total).

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: CHECK: s is poisoned; CHECK-NO-FLAG: s is not poisoned.

Relevant compiler/runtime knobs visible in the file include `-fsanitize=memory`, `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.
