# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/lsan_crash.cpp

## Purpose

This source is a LeakSanitizer regression test for threaded sanitizer behavior, C++ allocation interception, leak detection. The test name and checks focus on the `lsan_crash.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `foo`, `main`. Important runtime/library APIs exercised include `__lsan_do_recoverable_leak_check`. Header dependencies expose `atomic`, `memory`, `sanitizer/lsan_interface.h`, `thread`, `vector`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `atomic`, `memory`, `sanitizer/lsan_interface.h`, `thread`, `vector`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -O2 %s --std=c++14 -o %t && %run %t`. The report is based on this file's directives, declarations, and checks only.
