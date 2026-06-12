# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/musttail.cpp

## Purpose

This source is a HWAddressSanitizer regression test for musttail. The test name and checks focus on the `musttail.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `bar`, `foo`, `main`. Stateful globals/buffers include `A`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting. Helper functions such as `foo`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

The source has no explicit includes and relies on compiler builtins or declarations in the test body. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: pointer-tagging`. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `REQUIRES: pointer-tagging`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -mllvm -hwasan-use-stack-safety=0 %s -o %t; %run %t`. The report is based on this file's directives, declarations, and checks only.
