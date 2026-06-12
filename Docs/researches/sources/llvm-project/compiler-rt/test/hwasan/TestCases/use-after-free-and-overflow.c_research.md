# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/use-after-free-and-overflow.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-free diagnostics, heap buffer overflow diagnostics, allocator interception, runtime diagnostic printing. The file-level comments state: Checks that we do not print a faraway buffer overrun if we find a use-after-free. Leave at least one granule of gap to the allocation.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `distance`. Macros used to shape the test include `ALLOC_ATTEMPTS`. Important runtime/library APIs exercised include `__hwasan_tag_pointer`, `__hwasan_enable_allocator_tagging`, `__hwasan_tag_memory`, `malloc`, `free`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK-NOT`, `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 %s -o %t; not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
