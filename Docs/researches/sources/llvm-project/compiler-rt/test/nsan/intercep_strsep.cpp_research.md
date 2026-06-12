# Research: sources/llvm-project/compiler-rt/test/nsan/intercep_strsep.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/nsan/intercep_strsep.cpp` is a regression test that exercises NumericalStabilitySanitizer instrumentation or runtime behavior. The file focuses on `intercep_strsep.cpp` / intercep strsep, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `input`.

Sanitizer/runtime APIs exercised: `__nsan_dump_shadow_mem`.

External C/C++/POSIX APIs under test: `strsep`.

Headers show dependencies on `cstring`, `iostream`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through while ( x1, often matching separate `RUN` macro variants. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `cstring`, `iostream`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with NumericalStabilitySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to NumericalStabilitySanitizer instrumentation and runtime reporting of floating-point instability.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_nsan -O2 %s -o %t; RUN: %run %t 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 1 annotated expectation line(s), covering prefixes or messages such as: CHECK: 0x{{[a-f0-9]*}}:    _.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
