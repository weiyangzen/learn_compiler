# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/use_globals_unused.cpp

## Purpose

This source is a LeakSanitizer regression test for global variable tagging, runtime diagnostic printing, leak detection, leak suppression handling. The file-level comments state: Test that unused globals are included in the root set. FIXME: This check is not very important and fails on arm7. %env_lsan_opts="use_stacks=0:use_registers=0:use_globals=0" not %run %t 2>&1 | FileCheck %s --check-prefixes=LEAK

## Important APIs and Data Structures

Entry points/helpers: `set`, `foo`, `main`. Stateful globals/buffers include `a`. Header dependencies expose `stdio.h`, `stdlib.h`, `string.h`.

## Control Flow

The lit script builds and runs the program through 4 `RUN:` directives. At runtime, `main` executes a compact scenario intended to trigger or avoid sanitizer reporting. Helper functions such as `foo`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `string.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t.o`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization.

## Test and Build Signals

There are 4 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -O2 %s -DTEST_LIB -c -o %t.o; %clangxx_lsan -O2 %s %t.o -o %t; %env_lsan_opts="use_stacks=0:use_registers=0:use_globals=1" %run %t 2>&1 | FileCheck %s --implicit-check-not=leak`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
