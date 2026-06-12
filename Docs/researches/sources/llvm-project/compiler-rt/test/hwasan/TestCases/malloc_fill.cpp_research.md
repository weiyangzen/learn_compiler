# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/malloc_fill.cpp

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, C++ allocation interception, runtime diagnostic printing. The file-level comments state: Check that we fill malloc-ed memory correctly. With asan allocator this makes sure we get memory from mmap.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `malloc`, `mmap`. Header dependencies expose `stdio.h`.

## Control Flow

The lit script builds and runs the program through 6 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, matches diagnostics with FileCheck.

## Dependencies

Source headers: `stdio.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`, `%env_hwasan_opts`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 6 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK-0`, `CHECK-10-8`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan %s -o %t; %run %t | FileCheck %s --check-prefix=CHECK-0; %env_hwasan_opts=max_malloc_fill_size=20 %run %t | FileCheck %s --check-prefix=CHECK-20-be`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
