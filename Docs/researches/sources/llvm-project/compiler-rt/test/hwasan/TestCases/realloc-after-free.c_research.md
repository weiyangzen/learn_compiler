# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/realloc-after-free.c

## Purpose

This source is a HWAddressSanitizer regression test for threaded sanitizer behavior, allocator interception, reallocation interception, runtime diagnostic printing. The test name and checks focus on the `realloc-after-free.c` scenario.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `realloc_size`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_disable_allocator_tagging`, `malloc`, `realloc`, `free`. Header dependencies expose `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 4 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 4 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`, `CHECK-NOT`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t; not %run %t 50 2>&1 | FileCheck %s; not %run %t 40 2>&1 | FileCheck %s`. The report is based on this file's directives, declarations, and checks only.
