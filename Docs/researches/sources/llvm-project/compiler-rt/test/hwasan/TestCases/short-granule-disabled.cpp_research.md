# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/short-granule-disabled.cpp

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, memory intrinsic interception. The file-level comments state: Regression test for https://reviews.llvm.org/D107938#2961070, where, on reusing an allocation, we forgot to reset the short granule tag if the allocator was disabled. This lead to a false positive magic-string mismatch.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `malloc`, `free`, `memset`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `string.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` allocates and releases memory, calls intercepted memory routines.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `string.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits. Compiler intrinsic lowering can bypass the intended interceptor unless optimization and built-in settings are controlled by the `RUN:` lines.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan %s -o %t && %run %t 2>&1`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
