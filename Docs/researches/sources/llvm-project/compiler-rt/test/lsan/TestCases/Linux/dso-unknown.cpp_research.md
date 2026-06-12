# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/Linux/dso-unknown.cpp

## Purpose

This source is a LeakSanitizer regression test for allocator interception, leak detection, leak suppression handling. The file-level comments state: Build a library with origin tracking and an executable w/o origin tracking. Test that origin tracking is enabled at runtime.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__lsan_default_suppressions`, `malloc`, `dlopen`, `dlclose`. Header dependencies expose `stdlib.h`, `assert.h`, `dlfcn.h`, `string`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `stdlib.h`, `assert.h`, `dlfcn.h`, `string`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t-so.so`, `%t`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -O0 %s -DBUILD_SO -fPIC -shared -o %t-so.so; %clangxx_lsan -O0 %s -ldl -o %t && not %run %t 2>&1 | FileCheck %s; %clangxx_lsan -O0 %s -ldl -o %t -DSUPPRESS_LEAK && %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
