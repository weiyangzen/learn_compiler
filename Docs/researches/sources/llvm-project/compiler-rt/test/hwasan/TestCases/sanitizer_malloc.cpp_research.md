# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/sanitizer_malloc.cpp

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, reallocation interception. The file-level comments state: Test allocator aliases. sanity check

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__sanitizer_posix_memalign`, `__sanitizer_memalign`, `__sanitizer_aligned_alloc`, `__sanitizer___libc_memalign`, `__sanitizer_valloc`, `__sanitizer_pvalloc`, `__sanitizer_free`, `__sanitizer_cfree`, `__sanitizer_malloc_usable_size`, `__sanitizer_mallinfo`, `__sanitizer_mallopt`, `__sanitizer_malloc_stats`. Header dependencies expose `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` allocates and releases memory.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -O0 %s -o %t && %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
