# Research: sources/llvm-project/compiler-rt/test/msan/c-strdup.c

## Purpose

`sources/llvm-project/compiler-rt/test/msan/c-strdup.c` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `c-strdup.c` / c strdup, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `buf`.

External C/C++/POSIX APIs under test: `strdup`.

Headers show dependencies on `stdlib.h`, `string.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x1, often matching separate `RUN` macro variants. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `stdlib.h`, `string.h`.

literal test flags/substitutions: `%clang`, `%run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clang_msan -O0 %s -o %t && %run %t >%t.out 2>&1; RUN: %clang_msan -O1 %s -o %t && %run %t >%t.out 2>&1; RUN: %clang_msan -O2 %s -o %t && %run %t >%t.out 2>&1; ... (4 total).

Relevant compiler/runtime knobs visible in the file include `%clang`, `%run`.
