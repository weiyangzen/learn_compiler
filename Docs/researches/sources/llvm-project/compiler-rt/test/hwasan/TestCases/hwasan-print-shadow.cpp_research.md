# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/hwasan-print-shadow.cpp

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, runtime diagnostic printing. The file-level comments state: Simulate short granule tags. Write tags to shadow.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_tag_memory`, `__hwasan_tag_pointer`, `__hwasan_print_shadow`, `malloc`, `free`. Header dependencies expose `assert.h`, `stdlib.h`, `sys/mman.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `assert.h`, `stdlib.h`, `sys/mman.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`, `CHECK-NEXT`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -DSIZE=16 -O0 %s -o %t && %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
