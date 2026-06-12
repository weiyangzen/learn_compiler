# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/create_thread_leak.cpp

## Purpose

This source is a LeakSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, allocator interception, leak detection. The file-level comments state: Test handling of arg and retval of child thread. This test appears to be flaky on x86_64-darwin buildbots. // This test is also flaky on the powerpc based buildbots.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `detach`, `leak_arg`, `leak_retval`, `n`. Important runtime/library APIs exercised include `__lsan_do_recoverable_leak_check`, `pthread_t`, `pthread_create`, `pthread_detach`, `pthread_join`, `malloc`, `free`. Header dependencies expose `pthread.h`, `stdlib.h`, `sanitizer/lsan_interface.h`.

## Control Flow

The lit script builds and runs the program through 5 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, creates worker threads, allocates and releases memory.

## Dependencies

Source headers: `pthread.h`, `stdlib.h`, `sanitizer/lsan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: darwin`; `UNSUPPORTED: ppc`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 5 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: darwin`; `UNSUPPORTED: ppc`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan -pthread %s -o %t; not %run %t 10 1 0 0 2>&1 | FileCheck %s --check-prefixes=LEAK,LEAK123; not %run %t 10 0 1 0 2>&1 | FileCheck %s --check-prefixes=LEAK,LEAK234`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
