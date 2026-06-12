# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/suppressions_default.cpp

## Purpose

This source is a LeakSanitizer regression test for allocator interception, runtime diagnostic printing, leak detection, leak suppression handling. The test name and checks focus on the `suppressions_default.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `LSanTestLeakingFunc`, `main`. Important runtime/library APIs exercised include `__lsan_default_suppressions`, `malloc`. Header dependencies expose `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` allocates and releases memory, matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -o %t; %env_lsan_opts=use_registers=0:use_stacks=0 not %run %t 2>&1 | FileCheck %s`. The report is based on this file's directives, declarations, and checks only.
