# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/Linux/fork_and_leak.cpp

## Purpose

This source is a LeakSanitizer regression test for allocator interception, leak detection, fork interaction. The file-level comments state: Test that leaks detected after forking without exec(). / Fails on clang-cmake-aarch64-full (glibc 2.27-3ubuntu1.4).

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `status`. Important runtime/library APIs exercised include `malloc`, `fork`. Header dependencies expose `assert.h`, `stdlib.h`, `sys/wait.h`, `unistd.h`.

## Control Flow

The lit script builds and runs the program through 1 `RUN:` directive. At runtime, `main` forks child processes, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `assert.h`, `stdlib.h`, `sys/wait.h`, `unistd.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_lsan`, `%s`, `%t`, `%run`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `UNSUPPORTED: target=aarch64{{.*}}`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 1 `RUN:` directive; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `UNSUPPORTED: target=aarch64{{.*}}`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_lsan %s -o %t && not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
