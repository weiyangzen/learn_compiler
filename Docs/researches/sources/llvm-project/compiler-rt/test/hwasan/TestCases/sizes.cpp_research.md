# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/sizes.cpp

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, reallocation interception, C++ allocation interception, memory intrinsic interception. The file-level comments state: This test requires operator new to be intercepted by the hwasan runtime, so we need to avoid linking against libc++. Tests for various edge cases related to sizes, notably the maximum size the

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `MallocSize`, `size`. Important runtime/library APIs exercised include `__sanitizer_reallocarray`, `__sanitizer_get_allocated_size`, `malloc`, `calloc`, `realloc`, `free`, `memset`, `operator new`. Header dependencies expose `assert.h`, `malloc.h`, `stdlib.h`, `string.h`, `limits`, `new`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 18 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, calls intercepted memory routines.

## Dependencies

Source headers: `assert.h`, `malloc.h`, `stdlib.h`, `string.h`, `limits`, `new`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits. Compiler intrinsic lowering can bypass the intended interceptor unless optimization and built-in settings are controlled by the `RUN:` lines.

## Test and Build Signals

There are 18 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan %s -nostdlib++ -lstdc++ -o %t || %clangxx_hwasan %s -o %t; %env_hwasan_opts=allocator_may_return_null=0 not %run %t malloc 2>&1          | FileCheck %s --check-prefix=CHECK-max; %env_hwasan_opts=allocator_may_return_null=1     %run %t malloc 2>&1`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
