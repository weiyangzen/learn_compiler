# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/set-error-report-callback.cpp

## Purpose

This source is a HWAddressSanitizer regression test for threaded sanitizer behavior, allocator interception, runtime diagnostic printing. The test name and checks focus on the `set-error-report-callback.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_set_error_report_callback`, `malloc`, `free`. Header dependencies expose `stdio.h`, `stdlib.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan %s -o %t && not %run %t 2>&1 | FileCheck %s`. The report is based on this file's directives, declarations, and checks only.
