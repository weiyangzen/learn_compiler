# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/use-after-free.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-free diagnostics, threaded sanitizer behavior, allocator interception, runtime diagnostic printing. The file-level comments state: If we instrument using calls (default on x86), main is not the top frame of the fault. Offset is 5 or 11 depending on left/right alignment.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `r`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_disable_allocator_tagging`, `malloc`, `free`. Header dependencies expose `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 5 `RUN:` directives. At runtime, `main` allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 5 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 -DISREAD=1 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK; %clang_hwasan -O1 -DISREAD=1 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK; %clang_hwasan -O2 -DISREAD=1 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefixes=CHECK`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
