# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/hwasan_symbolize_stack_overflow.cpp

## Purpose

This source is a HWAddressSanitizer regression test for symbolization output. The file-level comments state: TOOFAR-NOT: Potentially referenced stack object: AFTER0:   0 bytes after a variable "x" in stack frame of function "main" AFTER1:   1 bytes after a variable "x" in stack frame of function "main"

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `sink`, `x`. Header dependencies expose `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 9 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, matches diagnostics with FileCheck.

## Dependencies

Source headers: `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%t`, `%clang_hwasan`, `%s`, `%t/hwasan_overflow`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

There are 9 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `rm -rf %t; mkdir %t; %clang_hwasan -Wl,--build-id -g %s -o %t/hwasan_overflow; %env_hwasan_opts=symbolize=0 not %run %t/hwasan_overflow 16 2>&1 | hwasan_symbolize --symbols %t --index | FileCheck %s --check-prefixes=CHECK,AFTER0`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
