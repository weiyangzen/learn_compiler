# Research: sources/llvm-project/compiler-rt/test/msan/dtor-base-access.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/dtor-base-access.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `dtor-base-access.cpp` / dtor base access, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `Base`, `TrivialBaseBefore`, `TrivialBaseAfter`, `Derived`, `Base::~Base`, `Derived::~Derived`, `main`.

Data structures/classes declared locally: `Base`, `TrivialBaseBefore`, `TrivialBaseAfter`, `Derived`.

Notable globals or test data: `b`, `tb0`, `tb1`, `d`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`, `__msan_print_shadow`.

Headers show dependencies on `sanitizer/msan_interface.h`, `assert.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `assert.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -O0 -fsanitize-memory-use-after-dtor -fsanitize-memory-track-origins -o %t && %run %t 2>&1 | FileCheck %s; RUN: %clangxx_msan %s -O1 -fsanitize-memory-use-after-dtor -fsanitize-memory-track-origins -o %t && %run %t 2>&1 | FileCheck %s; RUN: %clangxx_msan %s -O2 -fsanitize-memory-use-after-dtor -fsanitize-memory-track-origins -o %t && %run %t 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 12 annotated expectation line(s), covering prefixes or messages such as: CHECK: Member fields were destroyed; CHECK: {{#0 0x.* in __sanitizer_dtor_callback}}; CHECK: {{#1 0x.* in .*~Derived.*cpp:}}[[@LINE-56]]:; CHECK: {{#2 0x.* in .*~Derived.*cpp:}}[[@LINE-21]]:; CHECK: Member fields were destroyed; ... .

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
