# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/override-new-delete.cpp

## Purpose

This source is a HWAddressSanitizer regression test for C++ allocation interception. The test name and checks focus on the `override-new-delete.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `new`, `main`. Important runtime/library APIs exercised include `operator new`, `operator delete`. Header dependencies expose `stddef.h`, `new`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` allocates and releases memory. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stddef.h`, `new`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan %s -o %t`. The report is based on this file's directives, declarations, and checks only.
