# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/malloc-align.c

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception, global variable tagging, runtime diagnostic printing. The file-level comments state: Test malloc alignment.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `size`, `alignment`, `res`. Important runtime/library APIs exercised include `malloc`, `free`. Header dependencies expose `assert.h`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting.

## Dependencies

Source headers: `assert.h`, `sanitizer/allocator_interface.h`, `sanitizer/hwasan_interface.h`, `stdio.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -mllvm -hwasan-globals=0 %s -o %t; %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
