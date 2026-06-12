# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/swapcontext.cpp

## Purpose

This source is a LeakSanitizer regression test for C++ allocation interception, memory intrinsic interception, runtime diagnostic printing, leak detection. The file-level comments state: We can't unwind stack if we're running coroutines on heap-allocated memory. Make sure we don't report these leaks. Heap-allocated

## Important APIs and Data Structures

Entry points/helpers: `Child`, `main`. Stateful globals/buffers include `child_stack`, `stack_memory`. Important runtime/library APIs exercised include `memset`, `ucontext_t`, `swapcontext`, `makecontext`. Header dependencies expose `sanitizer_common/sanitizer_ucontext.h`, `stdio.h`, `string.h`, `unistd.h`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, calls intercepted memory routines, matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `sanitizer_common/sanitizer_ucontext.h`, `stdio.h`, `string.h`, `unistd.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: target={{(arm|aarch64|loongarch64|powerpc64).*}},android`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits. Compiler intrinsic lowering can bypass the intended interceptor unless optimization and built-in settings are controlled by the `RUN:` lines.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: target={{(arm|aarch64|loongarch64|powerpc64).*}},android`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -o %t; %env_lsan_opts= %run %t 2>&1; %env_lsan_opts= not %run %t foo 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
