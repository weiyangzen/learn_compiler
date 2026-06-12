# Research: sources/llvm-project/compiler-rt/test/nsan/alloca.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/nsan/alloca.cpp` is a regression test that exercises NumericalStabilitySanitizer instrumentation or runtime behavior. The file focuses on `alloca.cpp` / alloca, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `size`.

Sanitizer/runtime APIs exercised: `__nsan_dump_shadow_mem`.

Headers show dependencies on `cstddef`, `helpers.h`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 4 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `cstddef`, `helpers.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with NumericalStabilitySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to NumericalStabilitySanitizer instrumentation and runtime reporting of floating-point instability.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_nsan -O0 -g %s -o %t; RUN: %run %t 2>&1 | FileCheck %s; RUN: %clangxx_nsan -O3 -g %s -o %t; ... (4 total).

FileCheck/diagnostic anchors include 1 annotated expectation line(s), covering prefixes or messages such as: CHECK: {{.*}} f0 f1 f2 f3 f0 f1 f2 f3 __ __ __ __ (1.00000000000000000000) (2.00000000000000000000).

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
