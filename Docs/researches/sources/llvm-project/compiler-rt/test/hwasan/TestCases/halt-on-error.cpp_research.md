# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/halt-on-error.cpp

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception. The file-level comments state: COMMON: READ of size 4 at When instrumenting with callbacks, main is actually #1, and #0 is __hwasan_load4. COMMON: #{{.*}} in main {{.*}}halt-on-error.cpp:[[@LINE-3]]

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_disable_allocator_tagging`, `__hwasan_load4`, `malloc`, `free`. Header dependencies expose `stdlib.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 12 `RUN:` directives. At runtime, `main` allocates and releases memory.

## Dependencies

Source headers: `stdlib.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`, `%env_hwasan_opts`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 12 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s --check-prefixes=COMMON; %clangxx_hwasan -O0 %s -o %t && not %env_hwasan_opts=halt_on_error=1 %run %t 2>&1 | FileCheck %s --check-prefix=COMMON; %clangxx_hwasan -O0 %s -o %t && not %env_hwasan_opts=halt_on_error=0 %run %t 2>&1 | File...`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
