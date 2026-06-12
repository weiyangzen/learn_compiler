# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/try-catch.cpp

## Purpose

This source is a HWAddressSanitizer regression test for thread creation and teardown, threaded sanitizer behavior, allocator interception, runtime diagnostic printing. The file-level comments state: This test is broken with shared libstdc++ / libc++ on Android. C++ tests on x86_64 require instrumented libc++/libstdc++. RISC-V target doesn't support oldrt

## Important APIs and Data Structures

Entry points/helpers: `optimization_barrier`, `h`, `g`, `hwasan_read`, `after_catch`, `f`, `main`. Stateful globals/buffers include `x`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `pthread_attr_t`, `pthread_attr_init`, `pthread_attr_setstack`, `pthread_t`, `pthread_create`, `pthread_join`, `pthread_attr_destroy`, `malloc`, `free`. Header dependencies expose `cassert`, `cstdio`, `errno.h`, `limits.h`, `pthread.h`, `sanitizer/hwasan_interface.h`, `stdexcept`, `string.h`.

## Control Flow

The lit script builds and runs the program through 5 `RUN:` directives. At runtime, `main` creates worker threads, allocates and releases memory. Helper functions such as `h`, `g`, `hwasan_read`, `after_catch`, `f`, `main` create the relevant call stack or lifetime boundary.

## Dependencies

Source headers: `cassert`, `cstdio`, `errno.h`, `limits.h`, `pthread.h`, `sanitizer/hwasan_interface.h`, `stdexcept`, `string.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx_hwasan`, `%s`, `%t`, `%run`, `%clangxx_hwasan_oldrt`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `REQUIRES: aarch64-target-arch`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 5 `RUN:` directives; successful lit execution is the primary build/test signal. Feature annotations constrain where the signal is meaningful: `REQUIRES: aarch64-target-arch`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx_hwasan -static-libstdc++ %s -o %t && %run %t 2>&1 | FileCheck %s --check-prefix=GOOD; %clangxx_hwasan -static-libstdc++ -DMALLOCEDSTACK %s -o %t && %run %t 2>&1 | FileCheck %s --check-prefix=GOOD; %clangxx_hwasan -static-libstdc++ -DNO_SANITIZE_F %s -o %t && %run %t 2>&1 | FileCheck %s -...`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
