# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/sanity_check_pure_c.c

## Purpose

This source is a LeakSanitizer regression test for sanity check pure c. The file-level comments state: Check that we can build C code. error "This test must be built in C mode" FIXME: ideally this should somehow check that we don't have libstdc++

## Important APIs and Data Structures

Entry points/helpers: `main`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting.

## Dependencies

The source has no explicit includes and relies on compiler builtins or declarations in the test body. lit substitutions/tools used by the `RUN:` lines include `%clang_lsan`, `%s`, `%t`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The main risk is drift between the test's encoded assumptions and lit/compiler-rt configuration variables supplied by the broader build.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage.

## Source Notes

Representative `RUN:` coverage: `%clang_lsan %s -o %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
