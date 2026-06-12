# Research: sources/llvm-project/compiler-rt/test/msan/dtor-multiple-inheritance-nontrivial-class-members.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/dtor-multiple-inheritance-nontrivial-class-members.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `dtor-multiple-inheritance-nontrivial-class-members.cpp` / dtor multiple inheritance nontrivial class members, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `~Vector`, `VirtualBase`, `set_ptr`, `~VirtualBase`, `Intermediate`, `~Intermediate`, `Base`, `~Base`, `Derived`, `~Derived`, `main`.

Data structures/classes declared locally: `VirtualBase`, `Intermediate`, `Base`, `Derived`.

Notable globals or test data: `size`, `virtual_v`, `virtual_a`, `intermediate_a`, `base_a`, `base_v`, `base_b`, `derived_a`, `derived_v1`, `derived_v2`, `derived_b`, `derived_c`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`.

Headers show dependencies on `sanitizer/msan_interface.h`, `assert.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `assert.h`.

literal test flags/substitutions: `-fsanitize=memory`, `%clang`, `%clangxx`, `%run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -O0 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t >%t.out 2>&1; RUN: %clangxx_msan %s -O1 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t >%t.out 2>&1; RUN: %clangxx_msan %s -O2 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t >%t.out 2>&1.

Relevant compiler/runtime knobs visible in the file include `-fsanitize=memory`, `%clang`, `%clangxx`, `%run`.
