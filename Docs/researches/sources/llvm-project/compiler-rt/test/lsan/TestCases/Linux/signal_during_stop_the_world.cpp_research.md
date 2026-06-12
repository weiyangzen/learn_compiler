# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/Linux/signal_during_stop_the_world.cpp

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, runtime diagnostic printing, leak detection. The file-level comments state: Test StopTheWorld behavior during signal storm. Historically StopTheWorld crashed because did not handle EINTR properly. The test is somewhat convoluted, but that's what caused crashes previously.

## Important APIs and Data Structures

Entry points/helpers: `main`, `handler`. Local types: `sigaction`. Important runtime/library APIs exercised include `__lsan_do_leak_check`, `fork`, `signal`. Header dependencies expose `stdio.h`, `stdlib.h`, `signal.h`, `unistd.h`, `sys/types.h`, `sys/prctl.h`, `sys/wait.h`, `time.h`, `pthread.h`, `sanitizer/lsan_interface.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` creates worker threads, forks child processes, matches diagnostics with FileCheck. Helper functions such as `handler` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `stdio.h`, `stdlib.h`, `signal.h`, `unistd.h`, `sys/types.h`, `sys/prctl.h`, `sys/wait.h`, `time.h`, `pthread.h`, `sanitizer/lsan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Concurrency/process behavior can be timing-sensitive and platform-dependent.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
