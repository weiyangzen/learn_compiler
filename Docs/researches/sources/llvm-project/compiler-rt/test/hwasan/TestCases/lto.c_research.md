# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/lto.c

## Purpose

This source is a HWAddressSanitizer regression test for global variable tagging. The file-level comments state: Test globals with LTO, since it invokes the integrated assembler separately.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `x`. Header dependencies expose `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, matches diagnostics with FileCheck.

## Dependencies

Source headers: `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: pointer-tagging`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`, `CHECK-NOT`. Feature annotations constrain where the signal is meaningful: `REQUIRES: pointer-tagging`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -flto %s -o %t; not %run %t 1 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
