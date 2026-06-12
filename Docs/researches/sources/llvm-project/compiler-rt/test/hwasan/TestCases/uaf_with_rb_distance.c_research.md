# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/uaf_with_rb_distance.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-free diagnostics, allocator interception, runtime diagnostic printing. The file-level comments state: Checks how we print the developer note "hwasan_dev_note_heap_rb_distance". D10: hwasan_dev_note_heap_rb_distance: 90 1023 D42: hwasan_dev_note_heap_rb_distance: 58 1023

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `distance`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `malloc`, `free`. Header dependencies expose `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory.

## Dependencies

Source headers: `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t; not %run %t 10 2>&1 | FileCheck %s --check-prefix=D10; not %run %t 42 2>&1 | FileCheck %s --check-prefix=D42`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
