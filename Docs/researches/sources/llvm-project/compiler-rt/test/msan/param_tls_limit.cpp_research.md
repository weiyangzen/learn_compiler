# Research: sources/llvm-project/compiler-rt/test/msan/param_tls_limit.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/param_tls_limit.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `param_tls_limit.cpp` / param tls limit, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `f100`, `f800`, `f801`, `f1000`, `f_many`, `f_many2`, `main`.

Data structures/classes declared locally: `S`.

Notable globals or test data: `x`, `s100`, `s800`, `s801`, `s1000`, `i`, `d`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`.

Headers show dependencies on `sanitizer/msan_interface.h`, `assert.h`.

Preprocessor feature switches/macros include `OVERFLOW`, `NO_OVERFLOW`, `defined`, `PARTIAL_OVERFLOW`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x1, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `assert.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

Platform annotations: XFAIL: target={{(aarch64|loongarch64).*}}; XFAIL: target=s390x{{.*}}.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fno-sanitize-memory-param-retval -O0 %s -o %t && %run %t; RUN: %clangxx_msan -fno-sanitize-memory-param-retval -fsanitize-memory-track-origins -O0 %s -o %t && %run %t; RUN: %clangxx_msan -fno-sanitize-memory-param-retval -fsanitize-memory-track-origins=2 -O0 %s -o %t && %run %t.

The source declares gating annotations: XFAIL: target={{(aarch64|loongarch64).*}}; XFAIL: target=s390x{{.*}}.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
