# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/longjmp-out-of-range.c

## Purpose

This source is a HWAddressSanitizer regression test for setjmp/longjmp stack handling. The file-level comments state: Tag of local is never zero.

## Important APIs and Data Structures

Entry points/helpers: `f`, `main`. Stateful globals/buffers include `z`. Important runtime/library APIs exercised include `__hwasan_tag_pointer`, `__hwasan_handle_longjmp`. Header dependencies expose `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` jumps across stack frames, matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: pointer-tagging`. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `REQUIRES: pointer-tagging`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 %s -o %t && %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
