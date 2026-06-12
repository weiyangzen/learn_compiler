# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/reuse-threads.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/reuse-threads.cpp` checks HWASan tag state when thread resources are reused.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `pthread_barrier_t`, `pthread_barrier_wait`, `pthread_t`, `pthread_barrier_init`, `pthread_create`, `pthread_join`, `pthread_barrier_destroy`, `fprintf`. File-local functions or entry points: `start_stop_threads`, `main`. Includes: `assert.h`, `fcntl.h`, `pthread.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `sanitizer/hwasan_interface.h`. Macros/data constants: no file-local macros. The most important observable checks are: === test start ===; Creating  : T{{[0-9]+}} [[A:0x[0-9a-f]+]] stack:; Creating  : T{{[0-9]+}} [[B:0x[0-9a-f]+]] stack:.

## Control Flow

The test enters through `start_stop_threads`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `=== test start ===\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`assert.h`, `fcntl.h`, `pthread.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `sanitizer/hwasan_interface.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -mllvm -hwasan-globals=0 -mllvm -hwasan-instrument-stack=0 %s -o %t && %env_hwasan_opts=verbose_threads=1 %run %t 2>&1 | FileCheck %s No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
