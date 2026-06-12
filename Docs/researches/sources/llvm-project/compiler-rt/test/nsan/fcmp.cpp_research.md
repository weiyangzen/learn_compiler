# Research: sources/llvm-project/compiler-rt/test/nsan/fcmp.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/nsan/fcmp.cpp` is a regression test that exercises NumericalStabilitySanitizer instrumentation or runtime behavior. The file focuses on `fcmp.cpp` / fcmp, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `__attribute__`, `main`.

Notable globals or test data: `threshold`.

Headers show dependencies on `cmath`, `cstdio`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through for ( x1, often matching separate `RUN` macro variants. The lit flow has 3 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `cmath`, `cstdio`.

literal test flags/substitutions: `NSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with NumericalStabilitySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to NumericalStabilitySanitizer instrumentation and runtime reporting of floating-point instability.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_nsan -O2 -g %s -o %t; RUN: env NSAN_OPTIONS=check_cmp=true,halt_on_error=0 %run %t 2>&1 | FileCheck %s -check-prefix=CMP_ENABLE; RUN: env NSAN_OPTIONS=check_cmp=false,halt_on_error=0 %run %t 2>&1 | FileCheck %s -check-prefix=CMP_DISABLE.

FileCheck/diagnostic anchors include 1 annotated expectation line(s), covering prefixes or messages such as: CMP_ENABLE: WARNING: NumericalStabilitySanitizer: floating-point comparison results depend on precision.

Relevant compiler/runtime knobs visible in the file include `NSAN_OPTIONS`, `%clang`, `%clangxx`, `%run`, `FileCheck`.
