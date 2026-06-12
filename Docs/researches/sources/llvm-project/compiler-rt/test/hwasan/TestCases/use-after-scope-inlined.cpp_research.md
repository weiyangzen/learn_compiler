# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/use-after-scope-inlined.cpp

## Purpose

This source is a HWAddressSanitizer regression test for use-after-scope instrumentation. The file-level comments state: This is the ASAN test of the same name ported to HWAsan. Test with "-O2" only to make sure inlining (leading to use-after-scope) happens. "always_inline" is not enough, as Clang doesn't emit

## Important APIs and Data Structures

Entry points/helpers: `inlined`, `main`. Stateful globals/buffers include `x`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

The source has no explicit includes and relies on compiler builtins or declarations in the test body. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -O2 %s -o %t && \; not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
