# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/use-after-scope-goto.cpp

## Purpose

This source is a HWAddressSanitizer regression test for use-after-scope instrumentation. The file-level comments state: This is the ASAN test of the same name ported to HWAsan. Function jumps over variable initialization making lifetime analysis ambiguous. Asan should ignore such variable and program must not fail.

## Important APIs and Data Structures

Entry points/helpers: `f1`, `f2`, `f3`, `use`, `f4`, `main`. Stateful globals/buffers include `tmp`, `c`, `x`. Header dependencies expose `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting. Helper functions such as `f2`, `f3`, `use`, `f4`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch || riscv64-target-arch`.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -O0 %s -o %t && %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
