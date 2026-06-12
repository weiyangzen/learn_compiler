# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/short-granule-and-match-all-tag.cpp

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception. The test name and checks focus on the `short-granule-and-match-all-tag.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `malloc`, `free`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` allocates and releases memory.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -mllvm -hwasan-match-all-tag=0 %s -o %t && %run %t`. The report is based on this file's directives, declarations, and checks only.
