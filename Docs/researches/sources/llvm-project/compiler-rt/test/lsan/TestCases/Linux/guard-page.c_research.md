# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/Linux/guard-page.c

## Purpose

This source is a LeakSanitizer regression test for use-after-return instrumentation, thread creation and teardown, threaded sanitizer behavior, allocator interception. The file-level comments state: Check that if LSan finds that SP doesn't point into thread stack (e.g. if swapcontext is used), LSan will not hit the guard page. Missing 'getcontext' and 'makecontext' on Android.

## Important APIs and Data Structures

Entry points/helpers: `die`, `ctxfunc`, `thread`, `main`. Stateful globals/buffers include `ctxfunc_started`, `stack`, `i`. Important runtime/library APIs exercised include `pthread_cond_t`, `pthread_mutex_t`, `pthread_mutex_lock`, `pthread_cond_signal`, `pthread_mutex_unlock`, `pthread_t`, `pthread_create`, `pthread_cond_wait`, `malloc`, `ucontext_t`, `swapcontext`, `makecontext`. Header dependencies expose `errno.h`, `stdio.h`, `stdlib.h`, `string.h`, `pthread.h`, `ucontext.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` creates worker threads, allocates and releases memory. Helper functions such as `ctxfunc`, `thread`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `errno.h`, `stdio.h`, `stdlib.h`, `string.h`, `pthread.h`, `ucontext.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_lsan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: android`. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: android`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_lsan %s -o %t && %run %t`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
