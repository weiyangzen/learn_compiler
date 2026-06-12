# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/use-after-scope-capture.cpp

## Purpose

This source is a HWAddressSanitizer regression test for use-after-scope instrumentation. The file-level comments state: This is the ASAN test of the same name ported to HWAsan. We cannot assert the line, after the argument promotion pass this crashes in the BOOM line below instead, when the ref gets turned into a value.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `x`. Header dependencies expose `functional`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` matches diagnostics with FileCheck.

## Dependencies

Source headers: `functional`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan --std=c++11 -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
