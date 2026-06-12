# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/use-after-scope-dtor-order.cpp

## Purpose

This source is a HWAddressSanitizer regression test for use-after-scope instrumentation, runtime diagnostic printing. The file-level comments state: This is the ASAN test of the same name ported to HWAsan. It is incorrect to use "x" int IntHolder destructor, because "x" is "destroyed" earlier as it's declared later.

## Important APIs and Data Structures

Entry points/helpers: `IntHolder`, `set`, `main`. Local types: `IntHolder`. Stateful globals/buffers include `x`. Header dependencies expose `stdio.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, matches diagnostics with FileCheck. Helper functions such as `set`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdio.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -O1 %s -o %t && \; not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
