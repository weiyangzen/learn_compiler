# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/stack-uar-realign.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-return instrumentation. The file-level comments state: Dynamic stack realignment causes debug info locations to use non-FP-relative offsets because stack frames are realigned below FP, which means that we can't associate addresses with stack objects in this case. Ideally we should

## Important APIs and Data Structures

Entry points/helpers: `main`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` matches diagnostics with FileCheck.

## Dependencies

The source has no explicit includes and relies on compiler builtins or declarations in the test body. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: pointer-tagging`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK-NOT`. Feature annotations constrain where the signal is meaningful: `REQUIRES: pointer-tagging`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -g %s -o %t && not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
