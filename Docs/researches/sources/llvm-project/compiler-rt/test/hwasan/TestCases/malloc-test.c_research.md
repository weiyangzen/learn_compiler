# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/malloc-test.c

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception. The file-level comments state: Test basic malloc functionality.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__sanitizer_get_allocated_size`, `malloc`, `free`. Header dependencies expose `stdlib.h`, `assert.h`, `sanitizer/hwasan_interface.h`, `sanitizer/allocator_interface.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` allocates and releases memory.

## Dependencies

Source headers: `stdlib.h`, `assert.h`, `sanitizer/hwasan_interface.h`, `sanitizer/allocator_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t; %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
