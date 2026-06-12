# Research: sources/llvm-project/compiler-rt/test/msan/dtor-vtable-multiple-inheritance.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/dtor-vtable-multiple-inheritance.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `dtor-vtable-multiple-inheritance.cpp` / dtor vtable multiple inheritance, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `~A`, `A_Foo`, `~B`, `~D`, `D_Foo`, `~E`, `main`.

Data structures/classes declared locally: `A`, `B`, `C`, `D`, `E`.

Notable globals or test data: `x`, `y`, `z`, `w`, `u`.

Preprocessor feature switches/macros include `CVPTR`, `EAVPTR`, `EDVPTR`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x3, #ifdef x3, often matching separate `RUN` macro variants. The lit flow has 6 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan %s -O0 -fsanitize-memory-use-after-dtor -o %t && %run %t; RUN: %clangxx_msan %s -O1 -fsanitize-memory-use-after-dtor -o %t && %run %t; RUN: %clangxx_msan %s -O2 -fsanitize-memory-use-after-dtor -o %t && %run %t; ... (6 total).

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
