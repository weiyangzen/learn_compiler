# Research: sources/llvm-project/compiler-rt/test/nsan/malloc_hook.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/nsan/malloc_hook.cpp` is a regression test that exercises NumericalStabilitySanitizer instrumentation or runtime behavior. The file focuses on `malloc_hook.cpp` / malloc hook, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `__sanitizer_malloc_hook`, `__sanitizer_free_hook`, `MallocHook1`, `MallocHook2`, `FreeHook1`, `FreeHook2`, `allocate`, `main`.

Notable globals or test data: `x`.

Sanitizer/runtime APIs exercised: `__sanitizer_malloc_hook`, `__sanitizer_get_ownership`, `__sanitizer_free_hook`, `__sanitizer_install_malloc_and_free_hooks`.

External C/C++/POSIX APIs under test: `write`.

Headers show dependencies on `sanitizer/allocator_interface.h`, `stdlib.h`, `unistd.h`.

Preprocessor feature switches/macros include `WRITE`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through if ( x3, often matching separate `RUN` macro variants. The lit flow has 1 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/allocator_interface.h`, `stdlib.h`, `unistd.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

## Integration Points

Integrated through lit `RUN` commands that compile with NumericalStabilitySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to NumericalStabilitySanitizer instrumentation and runtime reporting of floating-point instability.

## Risks

The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_nsan %s -o %t && %run %t 2>&1 | FileCheck %s.

FileCheck/diagnostic anchors include 6 annotated expectation line(s), covering prefixes or messages such as: CHECK: MallocHook; CHECK: MH1; CHECK: MH2; CHECK: FreeHook; CHECK: FH1; ... .

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
