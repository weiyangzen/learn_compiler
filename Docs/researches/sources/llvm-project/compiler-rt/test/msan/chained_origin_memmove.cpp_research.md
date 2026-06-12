# Research: sources/llvm-project/compiler-rt/test/msan/chained_origin_memmove.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/chained_origin_memmove.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `chained_origin_memmove.cpp` / chained origin memmove, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `fn_g`, `fn_f`, `fn_h`, `main`.

Notable globals or test data: `xx`, `idx`, `z1`, `z2`.

External C/C++/POSIX APIs under test: `memmove`.

Headers show dependencies on `stdio.h`, `string.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 12 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `stdio.h`, `string.h`.

literal test flags/substitutions: `-mllvm`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fno-sanitize-memory-param-retval -fsanitize-memory-track-origins=2 -DOFFSET=0 -O3 %s -o %t && \; RUN:     not %run %t >%t.out 2>&1; RUN: FileCheck %s --check-prefix=CHECK --check-prefix=CHECK-Z1 --check-prefix=CHECK-%short-stack < %t.out; ... (12 total).

FileCheck/diagnostic anchors include 13 annotated expectation line(s), covering prefixes or messages such as: CHECK: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK: {{#0 .* in main .*chained_origin_memmove.cpp:}}[[@LINE-4]]; CHECK: Uninitialized value was stored to memory at; CHECK-FULL-STACK: {{#1 .* in fn_h.*chained_origin_memmove.cpp:}}[[@LINE-15]]; CHECK-SHORT-STACK: {{#0 .* in __msan_memmove.*msan_interceptors.cpp:}}; ... .

Relevant compiler/runtime knobs visible in the file include `-mllvm`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
