# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/strip_path_prefix.c

## Purpose

This source is a HWAddressSanitizer regression test for strip path prefix. The file-level comments state: Stack histories currently are not recorded on x86.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `t`, `zzz`, `yyy`. Header dependencies expose `assert.h`, `sanitizer/hwasan_interface.h`, `stdio.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` matches diagnostics with FileCheck.

## Dependencies

Source headers: `assert.h`, `sanitizer/hwasan_interface.h`, `stdio.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `XFAIL: target=x86_64{{.*}}`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `XFAIL: target=x86_64{{.*}}`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 -g %s -o %t && %env_hwasan_opts=strip_path_prefix=/TestCases/ not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
