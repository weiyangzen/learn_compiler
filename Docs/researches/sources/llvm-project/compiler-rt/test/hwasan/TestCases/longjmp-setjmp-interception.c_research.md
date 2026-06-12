# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/longjmp-setjmp-interception.c

## Purpose

This source is a HWAddressSanitizer regression test for setjmp/longjmp stack handling. The file-level comments state: We're testing that our longjmp interceptor untagged the previous stack. Hence the tag in memory should be zero.

## Important APIs and Data Structures

Entry points/helpers: `__attribute__`. Stateful globals/buffers include `internal_array`, `big_array`, `cur_env`, `temp`, `longjmp_retval`. Important runtime/library APIs exercised include `setjmp`, `longjmp`. Header dependencies expose `assert.h`, `setjmp.h`, `stdio.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, jumps across stack frames, matches diagnostics with FileCheck.

## Dependencies

Source headers: `assert.h`, `setjmp.h`, `stdio.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: pointer-tagging`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `REQUIRES: pointer-tagging`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -g %s -o %t; not %run %t 0 2>&1 | FileCheck %s; not %run %t -33 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
