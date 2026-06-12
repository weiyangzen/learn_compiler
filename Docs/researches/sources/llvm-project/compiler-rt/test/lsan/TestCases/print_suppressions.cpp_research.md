# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/print_suppressions.cpp

## Purpose

This source is a LeakSanitizer regression test for allocator interception, runtime diagnostic printing, leak detection, leak suppression handling. The file-level comments state: Print matched suppressions only if print_suppressions=1 AND at least one is matched. Default is print_suppressions=true.

## Important APIs and Data Structures

Entry points/helpers: `LSanTestLeakingFunc`, `main`. Important runtime/library APIs exercised include `__lsan_default_suppressions`, `malloc`. Header dependencies expose `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`.

## Control Flow

The lit script builds and runs the program through 5 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 5 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -o %t; %env_lsan_opts=use_registers=0:use_stacks=0:print_suppressions=0 %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-dont-print; %env_lsan_opts=use_registers=0:use_stacks=0 %run %t 2>&1 | FileCheck %s --check-prefix=CHECK-dont-print`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
