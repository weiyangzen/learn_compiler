# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/tag-mismatch-border-address.c

## Purpose

This source is a HWAddressSanitizer regression test for runtime diagnostic printing. The file-level comments state: Make sure we do not segfault when checking an address close to kLowMemEnd.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `sink`, `page_size`. Important runtime/library APIs exercised include `__hwasan_shadow_memory_dynamic_address`, `__hwasan_tag_pointer`, `mmap`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `sys/auxv.h`, `sys/mman.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, matches diagnostics with FileCheck.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`, `sys/auxv.h`, `sys/mman.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK-NOT`. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch || riscv64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan  %s -o %t; not %run %t 2>&1 | FileCheck %s --check-prefix=CHECK`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
