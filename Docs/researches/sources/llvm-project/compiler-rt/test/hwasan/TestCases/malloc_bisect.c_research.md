# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/malloc_bisect.c

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, symbolization output, runtime diagnostic printing. The file-level comments state: FIXME: Recursive call into malloc from stack->Print(). Or maybe this feature needs to be removed. We don't use it, but it's in the hot code. DUMP: [alloc] {{.*}} 10{{$}}

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_disable_allocator_tagging`, `malloc`, `free`. Header dependencies expose `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 8 `RUN:` directives. At runtime, `main` allocates and releases memory.

## Dependencies

Source headers: `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: internal_symbolizer`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 8 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: internal_symbolizer`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 %s -o %t; %env_hwasan_opts=malloc_bisect_left=0,malloc_bisect_right=0          not %run %t 2>&1 | \; FileCheck %s --check-prefix=CRASH`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
