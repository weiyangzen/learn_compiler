# Research: sources/llvm-project/compiler-rt/test/memprof/TestCases/malloc_hook.cpp

## Purpose

This source is a MemProfiler regression test for allocator interception, C++ allocation interception, global variable tagging, thread-local storage reachability. The file-level comments state: Check that MemProf correctly handles malloc and free hooks. Note: avoid calling functions that allocate memory in malloc/free to avoid infinite recursion.

## Important APIs and Data Structures

Entry points/helpers: `__sanitizer_malloc_hook`, `__sanitizer_free_hook`, `MallocHook1`, `MallocHook2`, `FreeHook1`, `FreeHook2`, `allocate`, `main`. Macros used to shape the test include `WRITE`. Important runtime/library APIs exercised include `__sanitizer_malloc_hook`, `__sanitizer_get_ownership`, `__sanitizer_free_hook`, `__sanitizer_install_malloc_and_free_hooks`, `malloc`, `free`. Header dependencies expose `sanitizer/allocator_interface.h`, `stdlib.h`, `unistd.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` matches diagnostics with FileCheck. Helper functions such as `__sanitizer_free_hook`, `MallocHook1`, `MallocHook2`, `FreeHook1`, `FreeHook2`, `allocate`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `sanitizer/allocator_interface.h`, `stdlib.h`, `unistd.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_memprof`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the MemProfiler lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_memprof -O2 %s -o %t && %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
