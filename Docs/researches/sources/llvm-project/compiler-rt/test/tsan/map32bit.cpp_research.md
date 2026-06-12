# Research: sources/llvm-project/compiler-rt/test/tsan/map32bit.cpp

## Purpose
Contains a focused ThreadSanitizer regression test in `map32bit.cpp` for sanitizer runtime behavior visible through the local APIs and lit directives.

## Important APIs/Data Structures
- Declared/defined symbols: `main`.
- Important runtime APIs exercised: `mmap`, `munmap`, `pthread_create`, `pthread_join`, `read`.

## Control Flow
Key execution symbols are `main`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. Concurrency is introduced through `pthread_create`, then reconciled with joins, waits, queues, or process waits.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `stdint.h`, `errno.h`, `sys/mman.h`
- POSIX pthread runtime
- Linux/glibc interceptors
- lit RUN pipeline: %clangxx_tsan -O1 %s -o %t && %deflake %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- Address-space layout and mapping limits can affect reproducibility, especially under constrained runners.
- Platform exclusions are part of the contract; changing them can produce false failures in unsupported modes.

## Test/Build Signals
- Directive summary: CHECK=2, RUN=1, UNSUPPORTED=1, XFAIL=6.
- Expected output/report markers include `WARNING: ThreadSanitizer`, `data race`, `DONE`.
- Gating/retry metadata: target=mips{{.*}}; target=aarch64{{.*}}; target=powerpc64{{.*}}; target=s390x{{.*}}; target=loongarch64{{.*}}; target=riscv64{{.*}}; darwin,target={{.*netbsd.*}}.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
