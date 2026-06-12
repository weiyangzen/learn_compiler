# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/Darwin/dispatch.mm

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, allocator interception, global variable tagging. The file-level comments state: Test for threads spawned with wqthread_start Tests for the Grand Central Dispatch. See http://developer.apple.com/library/mac/#documentation/Performance/Reference/GCD_libdispatch_Ref/Reference/reference.html

## Important APIs and Data Structures

Entry points/helpers: `worker_do_leak`, `TestGCDDispatch`, `main`. Important runtime/library APIs exercised include `pthread_create`, `pthread_yield_np`, `dispatch_Ref`, `dispatch_queue_t`, `dispatch_get_global_queue`, `dispatch_block_t`, `dispatch_async`, `dispatch_sync`, `malloc`. Header dependencies expose `dispatch/dispatch.h`, `pthread.h`, `stdlib.h`, `sanitizer_common/print_address.h`.

## Control Flow

The lit script builds and runs the program through 4 `RUN:` directives. At runtime, `main` creates worker threads, allocates and releases memory, matches diagnostics with FileCheck. Helper functions such as `TestGCDDispatch`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `dispatch/dispatch.h`, `pthread.h`, `stdlib.h`, `sanitizer_common/print_address.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t-async`, `%t-sync`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 4 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -DDISPATCH_ASYNC -o %t-async -framework Foundation; %clangxx_lsan %s -DDISPATCH_SYNC -o %t-sync -framework Foundation; %env_lsan_opts="report_objects=1:use_stacks=0:use_registers=0" not %run %t-async 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
