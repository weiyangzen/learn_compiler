# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/thread_context_crash.cpp

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, thread-local storage reachability. The file-level comments state: Check that concurent GetCurrentThread does not crash. For unknown reason linker can't resolve GetCurrentThread on https://ci.chromium.org/p/chromium/builders/try/mac_upload_clang.

## Important APIs and Data Structures

Entry points/helpers: `main`. Local types: `ThreadContextLsanBase`. Important runtime/library APIs exercised include `pthread_t`, `pthread_create`, `pthread_join`. Header dependencies expose `pthread.h`, `stdlib.h`, `vector`, `sanitizer/common_interface_defs.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` selects behavior from command-line arguments, creates worker threads.

## Dependencies

Source headers: `pthread.h`, `stdlib.h`, `vector`, `sanitizer/common_interface_defs.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: lsan-standalone`; `UNSUPPORTED: darwin`. Concurrency/process behavior can be timing-sensitive and platform-dependent.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `REQUIRES: lsan-standalone`; `UNSUPPORTED: darwin`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -O3 -pthread %s -o %t && %run %t 100`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
