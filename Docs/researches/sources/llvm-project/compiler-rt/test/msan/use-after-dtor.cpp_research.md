# Research: sources/llvm-project/compiler-rt/test/msan/use-after-dtor.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/use-after-dtor.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `use-after-dtor.cpp` / use after dtor, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `Simple`, `~Simple`, `main`.

Data structures/classes declared locally: `Simple`.

Notable globals or test data: `x_`, `buf`.

External C/C++/POSIX APIs under test: `new`.

Headers show dependencies on `sanitizer/msan_interface.h`, `assert.h`, `stdio.h`, `new`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 5 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `assert.h`, `stdio.h`, `new`.

literal test flags/substitutions: `-fsanitize=memory`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-UAD; RUN: %clangxx_msan %s -O1 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && not %t 2>&1 | FileCheck %s --check-prefix=CHECK-UAD; RUN: %clangxx_msan %s -O2 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-UAD; ... (5 total).

FileCheck/diagnostic anchors include 8 annotated expectation line(s), covering prefixes or messages such as: CHECK-UAD: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK-UAD: {{#0 0x.* in main.*use-after-dtor.cpp:}}[[@LINE-3]]; CHECK-ORIGINS: Member fields were destroyed; CHECK-ORIGINS: {{#0 0x.* in __sanitizer_dtor_callback}}; CHECK-ORIGINS: {{#1 0x.* in .*~Simple.*cpp:}}[[@LINE-24]]:; ... .

Relevant compiler/runtime knobs visible in the file include `-fsanitize=memory`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
