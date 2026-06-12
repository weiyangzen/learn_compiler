# Research: sources/llvm-project/compiler-rt/test/msan/chained_origin_limits.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/chained_origin_limits.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `chained_origin_limits.cpp` / chained origin limits, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `init`, `line_flush`, `buffered_write`, `fn1`, `fn2`, `fn3`, `main`.

Notable globals or test data: `stackbuf`, `p`, `write_sz`, `copy_sz`, `buf`.

External C/C++/POSIX APIs under test: `memcpy`, `write`, `memmove`.

Headers show dependencies on `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`.

Preprocessor feature switches/macros include `STACK`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, #ifdef x1, if ( x3, for ( x2, while ( x1, often matching separate `RUN` macro variants. The lit flow has 36 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `stdio.h`, `stdlib.h`, `string.h`, `unistd.h`.

literal test flags/substitutions: `-mllvm`, `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-memory-track-origins=2 -O3 %s -o %t; RUN: env MSAN_OPTIONS=origin_history_size=7 not %run %t >%t.out 2>&1; RUN: FileCheck %s --check-prefix=CHECK7 < %t.out; ... (36 total).

FileCheck/diagnostic anchors include 49 annotated expectation line(s), covering prefixes or messages such as: CHECK7: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK7-NOT: Uninitialized value was stored to memory at; CHECK7: Uninitialized value was stored to memory at; CHECK7-NOT: Uninitialized value was stored to memory at; CHECK7: Uninitialized value was stored to memory at; ... .

Relevant compiler/runtime knobs visible in the file include `-mllvm`, `MSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
