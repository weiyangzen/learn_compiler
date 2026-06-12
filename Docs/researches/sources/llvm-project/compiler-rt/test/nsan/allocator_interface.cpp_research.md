# Research: sources/llvm-project/compiler-rt/test/nsan/allocator_interface.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/nsan/allocator_interface.cpp` is a regression test that exercises NumericalStabilitySanitizer instrumentation or runtime behavior. The file focuses on `allocator_interface.cpp` / allocator interface, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `Test`, `main`.

Notable globals or test data: `allocated_bytes_before`, `size`.

Sanitizer/runtime APIs exercised: `__sanitizer_get_current_allocated_bytes`, `__sanitizer_get_estimated_allocated_size`, `__sanitizer_get_ownership`, `__sanitizer_get_allocated_size`, `__sanitizer_get_allocated_size_fast`, `__sanitizer_get_allocated_begin`, `__sanitizer_get_heap_size`, `__sanitizer_get_unmapped_bytes`, `__sanitizer_get_free_bytes`, `__sanitizer_purge_allocator`.

External C/C++/POSIX APIs under test: `malloc`, `free`.

Headers show dependencies on `assert.h`, `sanitizer/allocator_interface.h`, `stdio.h`, `stdlib.h`, `thread`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. The lit flow has 2 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `sanitizer/allocator_interface.h`, `stdio.h`, `stdlib.h`, `thread`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`.

## Integration Points

Integrated through lit `RUN` commands that compile with NumericalStabilitySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to NumericalStabilitySanitizer instrumentation and runtime reporting of floating-point instability.

## Risks

Main risks are stale FileCheck text, missing initialization assumptions, and sanitizer behavior changing without updating the lit expectations.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_nsan %s -o %t && %run %t 1234; RUN: %clangxx_nsan %s -o %t && %run %t 5678910.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`.
