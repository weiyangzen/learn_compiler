# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/register-dump-no-fp.cpp

## Purpose

This source is a HWAddressSanitizer regression test for C++ allocation interception. The file-level comments state: This test ensures that the CFA is implemented properly for slow (non-frame-pointer) unwinding.

## Important APIs and Data Structures

Entry points/helpers: `f`, `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_tag_pointer`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 8 `RUN:` directives. At runtime, `main` matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 8 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -fomit-frame-pointer -momit-leaf-frame-pointer \; -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK; %clangxx_hwasan -fomit-frame-pointer -momit-leaf-frame-pointer \`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
