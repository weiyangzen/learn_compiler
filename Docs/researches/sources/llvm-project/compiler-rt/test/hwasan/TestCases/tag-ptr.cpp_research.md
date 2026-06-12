# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/tag-ptr.cpp

## Purpose

This source is a HWAddressSanitizer regression test for runtime diagnostic printing. The test name and checks focus on the `tag-ptr.cpp` scenario.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_tag_pointer`, `__hwasan_get_tag_from_pointer`. Header dependencies expose `assert.h`, `memory`, `sanitizer/hwasan_interface.h`, `set`, `stdio.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting.

## Dependencies

Source headers: `assert.h`, `memory`, `sanitizer/hwasan_interface.h`, `set`, `stdio.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The main risk is drift between the test's encoded assumptions and lit/compiler-rt configuration variables supplied by the broader build.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -O0 %s -o %t && %run %t`. The report is based on this file's directives, declarations, and checks only.
