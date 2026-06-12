# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/Linux/cleanup_in_tsd_destructor.c

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, allocator interception, runtime diagnostic printing. The file-level comments state: Regression test for thread lifetime tracking. Thread data should be considered live during the thread's termination, at least until the user-installed TSD destructors have finished running (since they may contain

## Important APIs and Data Structures

Entry points/helpers: `key_destructor`, `main`. Stateful globals/buffers include `res`. Important runtime/library APIs exercised include `__lsan_do_leak_check`, `pthread_key_t`, `pthread_setspecific`, `pthread_key_create`, `pthread_t`, `pthread_create`, `pthread_join`, `malloc`. Header dependencies expose `assert.h`, `pthread.h`, `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`, `sanitizer_common/print_address.h`.

## Control Flow

The lit script builds and runs the program through 3 `RUN:` directives. At runtime, `main` creates worker threads, allocates and releases memory, matches diagnostics with FileCheck. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `assert.h`, `pthread.h`, `stdio.h`, `stdlib.h`, `sanitizer/lsan_interface.h`, `sanitizer_common/print_address.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: arm-linux || armhf-linux`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 3 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: arm-linux || armhf-linux`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_lsan %s -o %t; %env_lsan_opts="report_objects=1:use_registers=0:use_stacks=0:use_tls=1" %run %t; %env_lsan_opts="report_objects=1:use_registers=0:use_stacks=0:use_tls=0" not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
