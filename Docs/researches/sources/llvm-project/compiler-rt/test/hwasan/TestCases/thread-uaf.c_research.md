# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/thread-uaf.c

## Purpose

This source is a HWAddressSanitizer regression test for use-after-free diagnostics, thread creation and teardown, threaded sanitizer behavior, allocator interception. The file-level comments state: Tests UAF detection where Allocate/Deallocate/Use happen in separate threads.

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `state`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `pthread_t`, `pthread_create`, `pthread_join`, `malloc`, `free`. Header dependencies expose `pthread.h`, `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` creates worker threads, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `pthread.h`, `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`, `CHECK-DAG`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan %s -o %t && not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
