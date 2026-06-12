# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/preinit_array.c

## Purpose

This source is a HWAddressSanitizer regression test for global variable tagging. The file-level comments state: Test that HWASan shadow is initialized before .preinit_array functions run.

## Important APIs and Data Structures

Entry points/helpers: `StoreToGlobal`, `main`. Stateful globals/buffers include `Global`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

The source has no explicit includes and relies on compiler builtins or declarations in the test body. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t; %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
