# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/memcmp.cpp

## Purpose

This source is a HWAddressSanitizer regression test for use-after-free diagnostics, threaded sanitizer behavior, allocator interception, memory intrinsic interception. The test name and checks focus on the `memcmp.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `ForceCallInterceptor`, `main`. Stateful globals/buffers include `a`, `size`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `malloc`, `free`, `memcpy`, `memcmp`. Header dependencies expose `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`, `string.h`, `unistd.h`.

## Control Flow

The lit script builds and runs the program through 4 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, calls intercepted memory routines, matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `assert.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`, `string.h`, `unistd.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits. Compiler intrinsic lowering can bypass the intended interceptor unless optimization and built-in settings are controlled by the `RUN:` lines.

## Test and Build Signals

There are 4 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -O1 %s -o %t && not %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -O2 %s -o %t && not %run %t 2>&1 | FileCheck %s`. The report is based on this file's directives, declarations, and checks only.
