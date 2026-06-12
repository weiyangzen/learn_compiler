# Research: sources/llvm-project/compiler-rt/test/msan/dtor-vtable.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/dtor-vtable.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `dtor-vtable.cpp` / dtor vtable, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `~A`, `A_Foo`, `~B`, `B_Foo`, `~C`, `C_Foo`, `main`.

Data structures/classes declared locally: `A`, `B`, `C`.

Notable globals or test data: `x`, `y`, `z`.

Headers show dependencies on `sanitizer/msan_interface.h`, `stdio.h`, `assert.h`.

Preprocessor feature switches/macros include `VPTRA`, `VPTRCA`, `VPTRCB`, `VPTRC`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x4, #ifdef x4, often matching separate `RUN` macro variants. The lit flow has 7 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `stdio.h`, `assert.h`.

literal test flags/substitutions: `-fsanitize=memory`, `%clang`, `%clangxx`, `%run`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -O0 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t; RUN: %clangxx_msan %s -O1 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t; RUN: %clangxx_msan %s -O2 -fsanitize=memory -fsanitize-memory-use-after-dtor -o %t && %run %t; ... (7 total).

Relevant compiler/runtime knobs visible in the file include `-fsanitize=memory`, `%clang`, `%clangxx`, `%run`, `not %run`.
