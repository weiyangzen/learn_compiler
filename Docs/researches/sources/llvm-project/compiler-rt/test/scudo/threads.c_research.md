# Research: sources/llvm-project/compiler-rt/test/scudo/threads.c

## Purpose
tests Scudo allocator behavior for `threads`; lit directives include RUN. Source comments indicate: Tests parallel allocations and deallocations of memory chunks from a number of concurrent threads, with and without quarantine. This test passes if everything executes properly without crashing..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `free`, `malloc`, `printf`, `pthread_create`, `pthread_join`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `__sanitizer_get_heap_size`, `__sanitizer_get_current_allocated_bytes`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `num_threads`, `total_num_alloc`, `kMaxNumThreads`, `go`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for thread creation, assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<assert.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<sanitizer/allocator_interface.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 69 lines, 2129 bytes. Directive mix: 3 `RUN`. Representative lines: `RUN: %clang_scudo %s -o %t`; `RUN: %env_scudo_opts="QuarantineSizeKb=0:ThreadLocalQuarantineSizeKb=0"     %run %t 5 1000000 2>&1`; `RUN: %env_scudo_opts="QuarantineSizeKb=1024:ThreadLocalQuarantineSizeKb=64" %run %t 5 1000000 2>&1`.
