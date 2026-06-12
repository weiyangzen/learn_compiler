# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/heap-buffer-overflow-into.c

## Purpose

This source is a HWAddressSanitizer regression test for heap buffer overflow diagnostics, allocator interception, memory intrinsic interception, runtime diagnostic printing. The file-level comments state: Full granule.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `read_offset`, `size`, `access_size`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_test_shadow`, `malloc`, `free`, `memset`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `string.h`.

## Control Flow

The lit script builds and runs the program through 7 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, calls intercepted memory routines, matches diagnostics with FileCheck.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `string.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits. Compiler intrinsic lowering can bypass the intended interceptor unless optimization and built-in settings are controlled by the `RUN:` lines.

## Test and Build Signals

There are 7 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK_SMALL`, `CHECK_FULL`, `CHECK5`, `CHECK7`, `CHECK8`, `CHECK295`, `CHECK1`, `CHECK32-NOT`, `CHECK32`, `CHECK-LABEL`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan  %s -o %t; not %run %t   5  10  26 2>&1 | FileCheck %s --check-prefixes=CHECK,CHECK_SMALL,CHECK5; not %run %t   7  10  26 2>&1 | FileCheck %s --check-prefixes=CHECK,CHECK_SMALL,CHECK7`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
