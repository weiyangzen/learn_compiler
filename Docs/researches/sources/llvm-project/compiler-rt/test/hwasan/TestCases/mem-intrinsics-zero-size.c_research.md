# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/mem-intrinsics-zero-size.c

## Purpose

This source is a HWAddressSanitizer regression test for memory intrinsic interception. The test name and checks focus on the `mem-intrinsics-zero-size.c` scenario.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `a`. Important runtime/library APIs exercised include `memcpy`, `memmove`, `memset`. Header dependencies expose `string.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` calls intercepted memory routines.

## Dependencies

Source headers: `string.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Compiler intrinsic lowering can bypass the intended interceptor unless optimization and built-in settings are controlled by the `RUN:` lines.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t && %run %t`. The report is based on this file's directives, declarations, and checks only.
