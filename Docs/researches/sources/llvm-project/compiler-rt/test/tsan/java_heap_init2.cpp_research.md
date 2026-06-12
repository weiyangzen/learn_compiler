# Research: sources/llvm-project/compiler-rt/test/tsan/java_heap_init2.cpp

## Purpose
exercises ThreadSanitizer Java heap, lock, move, and symbolization interfaces in `java_heap_init2.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `jheap2`.
- Shared/static state includes `int const kSize = kPageSize - 1`, `int const kHeapSize2 = kSize + 1`.
- Important runtime APIs exercised: `__atomic`, `__tsan`, `atomic_*`, `mmap`, `munmap`, `read`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `main`, `jheap2`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__atomic`, `__tsan`, `atomic_*`, `mmap`, `munmap`, `read`.

## Dependencies
- local include(s): `java.h`
- system/library include(s): `errno.h`, `sys/mman.h`
- ThreadSanitizer public interface hooks
- Linux/glibc interceptors
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.
- Integrates with the local Java interface declarations shared by Java-mode tests.

## Risks
- Address-space layout and mapping limits can affect reproducibility, especially under constrained runners.
- Negative diagnostic checks can mask failures if the process exits early or output is redirected unexpectedly.

## Test/Build Signals
- Directive summary: CHECK=1, CHECK-NOT=1, RUN=1.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
