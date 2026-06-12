# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/test_shadow.c

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, runtime diagnostic printing. The file-level comments state: Empty range is always OK. Unlucky case when we cant distinguish between tag and short granule size. Underflow - the first byte is bad.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `real_sz`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_test_shadow`, `__hwasan_tag_pointer`, `malloc`, `free`. Header dependencies expose `assert.h`, `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` allocates and releases memory.

## Dependencies

Source headers: `assert.h`, `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t && %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
