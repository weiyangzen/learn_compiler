# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/globals-wrap-tag.c

## Purpose

This source is a HWAddressSanitizer regression test for global variable tagging. The file-level comments state: Tests that global tags wrap around successfully after tag 0xff on aarch64 or 0x3f on x86_64. Create >256 globals to ensure every tag is used.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `i`. Header dependencies expose `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments.

## Dependencies

Source headers: `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t; %run %t 0`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
