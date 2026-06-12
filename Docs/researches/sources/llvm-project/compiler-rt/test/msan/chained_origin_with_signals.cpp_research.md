# Research: sources/llvm-project/compiler-rt/test/msan/chained_origin_with_signals.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/chained_origin_with_signals.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `chained_origin_with_signals.cpp` / chained origin with signals, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `SignalHandler`, `main`.

Notable globals or test data: `y`, `z`.

External C/C++/POSIX APIs under test: `signal`.

Headers show dependencies on `signal.h`, `stdio.h`, `sys/types.h`, `unistd.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 6 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `signal.h`, `stdio.h`, `sys/types.h`, `unistd.h`.

literal test flags/substitutions: `-mllvm`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

Platform annotations: XFAIL: target={{.*netbsd.*}}.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup. Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fsanitize-memory-track-origins=2 -O3 %s -o %t && \; RUN:     not %run %t >%t.out 2>&1; RUN: FileCheck %s < %t.out; ... (6 total).

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: CHECK: WARNING: MemorySanitizer: use-of-uninitialized-value; CHECK-NOT: in SignalHandler.

The source declares gating annotations: XFAIL: target={{.*netbsd.*}}.

Relevant compiler/runtime knobs visible in the file include `-mllvm`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
