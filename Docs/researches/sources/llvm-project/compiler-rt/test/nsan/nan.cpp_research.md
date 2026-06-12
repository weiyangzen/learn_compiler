# Research: sources/llvm-project/compiler-rt/test/nsan/nan.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/nsan/nan.cpp` is a regression test that exercises NumericalStabilitySanitizer instrumentation or runtime behavior. The file focuses on `nan.cpp` / nan, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `ReturnNaN`, `main`.

Notable globals or test data: `ret`, `val`.

Headers show dependencies on `cmath`, `cstdio`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 6 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `cmath`, `cstdio`.

literal test flags/substitutions: `NSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.

## Integration Points

Integrated through lit `RUN` commands that compile with NumericalStabilitySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to NumericalStabilitySanitizer instrumentation and runtime reporting of floating-point instability.

## Risks

Expected-failure `not %run` lines require the program to fail for the intended sanitizer reason rather than an unrelated crash or assertion.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_nsan -O0 -g %s -o %t; RUN: env NSAN_OPTIONS=check_nan=true,halt_on_error=0 %run %t 2>&1 | FileCheck %s; RUN: %clangxx_nsan -O3 -g %s -o %t; ... (6 total).

FileCheck/diagnostic anchors include 2 annotated expectation line(s), covering prefixes or messages such as: CHECK: WARNING: NumericalStabilitySanitizer: NaN detected; CHECK: WARNING: NumericalStabilitySanitizer: NaN detected.

Relevant compiler/runtime knobs visible in the file include `NSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`, `not %run`.
