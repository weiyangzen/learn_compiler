# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/do_leak_check_override.cpp

## Purpose

This source is a LeakSanitizer regression test for allocator interception, global variable tagging, runtime diagnostic printing, leak detection. The file-level comments state: Test for __lsan_do_leak_check(). We test it by making the leak check run before global destructors, which also tests compatibility with HeapChecker's "normal" mode (LSan runs in "strict" mode by default).

## Important APIs and Data Structures

Entry points/helpers: `main`. Local types: `LeakyGlobal`. Important runtime/library APIs exercised include `__lsan_do_leak_check`, `malloc`. Header dependencies expose `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: arm-linux || armhf-linux`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: arm-linux || armhf-linux`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -o %t; %env_lsan_opts=use_stacks=0:use_registers=0 not %run %t 2>&1 | FileCheck --check-prefix=CHECK-strict %s; %env_lsan_opts=use_stacks=0:use_registers=0 not %run %t foo 2>&1 | FileCheck --check-prefix=CHECK-normal %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
