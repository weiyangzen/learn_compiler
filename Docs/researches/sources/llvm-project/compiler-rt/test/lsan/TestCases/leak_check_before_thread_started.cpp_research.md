# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/leak_check_before_thread_started.cpp

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, allocator interception, runtime diagnostic printing. The file-level comments state: Regression test for http://llvm.org/bugs/show_bug.cgi?id=21621 This test relies on timing between threads, so any failures will be flaky. Fixme: remove once test passes with hwasan

## Important APIs and Data Structures

Entry points/helpers: `create_detached_thread`, `main`. Stateful globals/buffers include `res`. Important runtime/library APIs exercised include `pthread_cond_t`, `pthread_mutex_t`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `pthread_t`, `pthread_attr_t`, `pthread_attr_init`, `pthread_attr_setdetachstate`, `pthread_create`, `pthread_attr_destroy`, `malloc`, `free`. Header dependencies expose `assert.h`, `pthread.h`, `stdio.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` creates worker threads, allocates and releases memory. Helper functions such as `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `assert.h`, `pthread.h`, `stdio.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: hwasan`. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: hwasan`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -o %t; %env_lsan_opts="log_pointers=1:log_threads=1" %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
