# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/recoverable_leak_check.cpp

## Purpose

This source is a LeakSanitizer regression test for allocator interception, symbolization output, runtime diagnostic printing, leak detection. The file-level comments state: Test for on-demand leak checking. Test that we correctly reset chunk tags.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__lsan_do_recoverable_leak_check`, `malloc`. Header dependencies expose `assert.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `sanitizer/lsan_interface.h`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `assert.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `sanitizer/lsan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: darwin`. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: darwin`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -o %t; %env_lsan_opts=use_stacks=0:use_registers=0:symbolize=0 %run %t foo 2>&1 | FileCheck %s; %env_lsan_opts=use_stacks=0:use_registers=0:symbolize=0 %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
