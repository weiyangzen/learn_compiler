# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/print_threads.c

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, runtime diagnostic printing. The file-level comments state: No pthread barriers on Darwin.

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `pthread_barrier_t`, `pthread_barrier_wait`, `pthread_t`, `pthread_barrier_init`, `pthread_create`. Header dependencies expose `assert.h`, `pthread.h`, `sanitizer/lsan_interface.h`, `stdio.h`, `stdlib.h`, `unistd.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` selects behavior from command-line arguments, creates worker threads, matches diagnostics with FileCheck.

## Dependencies

Source headers: `assert.h`, `pthread.h`, `sanitizer/lsan_interface.h`, `stdio.h`, `stdlib.h`, `unistd.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_lsan`, `%s`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `XFAIL: hwasan`; `UNSUPPORTED: darwin`. Concurrency/process behavior can be timing-sensitive and platform-dependent.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `XFAIL: hwasan`; `UNSUPPORTED: darwin`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_lsan %s -o %t && %env_lsan_opts=log_threads=1 %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
