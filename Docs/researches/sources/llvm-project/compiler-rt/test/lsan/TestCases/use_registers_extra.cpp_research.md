# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/use_registers_extra.cpp

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, allocator interception, runtime diagnostic printing. The file-level comments state: Test that registers of running threads are included in the root set. FIXME: Support more platforms. To store the pointer, choose a register which is unlikely to be reused by

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `sync`, `res`. Important runtime/library APIs exercised include `pthread_t`, `pthread_create`, `malloc`. Header dependencies expose `sanitizer_common/print_address.h`, `assert.h`, `pthread.h`, `sched.h`, `stdio.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 4 `RUN:` directives. At runtime, `main` creates worker threads, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `sanitizer_common/print_address.h`, `assert.h`, `pthread.h`, `sched.h`, `stdio.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: x86-target-arch && linux`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 4 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `REQUIRES: x86-target-arch && linux`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -pthread %s -o %t; %env_lsan_opts="report_objects=1:use_stacks=0:use_registers=0" not %run %t 2>&1 | FileCheck %s; %env_lsan_opts="report_objects=1:use_stacks=0:use_registers=1" %run %t 2>&1`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
