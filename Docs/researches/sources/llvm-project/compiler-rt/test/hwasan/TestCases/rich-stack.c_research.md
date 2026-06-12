# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/rich-stack.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-return instrumentation, threaded sanitizer behavior, leak detection. The file-level comments state: Test how stack frames are reported (not fully implemented yet).

## Important APIs and Data Structures

Entry points/helpers: `USE`, `USE2`, `USE4`, `FOO`, `BAR`, `main`. Stateful globals/buffers include `depth`, `err_depth`, `offset`. Header dependencies expose `stdint.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments. Helper functions such as `USE2`, `USE4`, `FOO`, `BAR`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdint.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: pointer-tagging`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `REQUIRES: pointer-tagging`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t; not %run %t 3 2 -1 2>&1 | FileCheck %s --check-prefix=R321`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
