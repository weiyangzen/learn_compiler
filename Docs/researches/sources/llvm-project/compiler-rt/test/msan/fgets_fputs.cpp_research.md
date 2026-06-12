# Research: sources/llvm-project/compiler-rt/test/msan/fgets_fputs.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/fgets_fputs.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `fgets_fputs.cpp` / fgets fputs, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `test_fgets`, `test_fputs`, `test_puts`, `main`.

Notable globals or test data: `c`, `buf`.

External C/C++/POSIX APIs under test: `fopen`, `fgets`, `fclose`, `fputs`.

Headers show dependencies on `stdio.h`, `stdlib.h`, `string.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x4, often matching separate `RUN` macro variants. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `stdio.h`, `stdlib.h`, `string.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -g %s -o %t; RUN: %run %t; RUN: not %run %t 2 2>&1 | FileCheck %s --check-prefix=CHECK-FPUTS; ... (4 total).

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: CHECK-FPUTS: Uninitialized bytes in fputs at offset 0 inside; CHECK-PUTS: Uninitialized bytes in puts at offset 0 inside.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
