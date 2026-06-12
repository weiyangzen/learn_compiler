# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/tail-magic.c

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, runtime diagnostic printing. The file-level comments state: Tests free_checks_tail_magic=1. Overwrite the tail in a non-hwasan function so that we don't detect the stores as OOB.

## Important APIs and Data Structures

Entry points/helpers: `overwrite_tail`, `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_print_shadow`, `malloc`, `free`. Header dependencies expose `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 9 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 9 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`, `CHECK-NONLASTGRANULE`, `CHECK-LASTGRANULE`, `CHECK-NEXT`, `CHECK-NONLASTGRANULE-NEXT`, `CHECK-LASTGRANULE-NEXT`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t; %env_hwasan_opts=free_checks_tail_magic=0     %run %t; %env_hwasan_opts=free_checks_tail_magic=1 not %run %t 2>&1 | \`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
