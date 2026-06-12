# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/new-test.cpp

## Purpose

This source is a HWAddressSanitizer regression test for C++ allocation interception. The file-level comments state: Test basic new functionality.

## Important APIs and Data Structures

Entry points/helpers: `operator_new_delete`, `operator_new_delete_array`, `main`. Stateful globals/buffers include `buffer`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__sanitizer_get_allocated_size`, `operator new`, `operator delete`. Header dependencies expose `cassert`, `cstdint`, `cstdlib`, `new`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` allocates and releases memory. Helper functions such as `operator_new_delete_array`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `cassert`, `cstdint`, `cstdlib`, `new`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -std=c++17 %s -o %t; %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
