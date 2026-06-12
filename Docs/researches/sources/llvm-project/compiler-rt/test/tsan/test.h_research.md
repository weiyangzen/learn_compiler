# Research: sources/llvm-project/compiler-rt/test/tsan/test.h

## Purpose
Shared test support header used by the listed sanitizer tests. The source is a focused compiler-rt test artifact, so its value is in the exact sanitizer-visible behavior encoded by its lit commands and FileCheck assertions rather than in reusable production logic.

## Important APIs/Data Structures
- Includes: <pthread.h>, <stdlib.h>, <stdio.h>, <unistd.h>, <dlfcn.h>, <stddef.h>, <sched.h>, <stdarg.h>, "sanitizer_common/print_address.h", <sanitizer/tsan_interface.h>, ... .
- Key functions/entry points: `barrier_init`, `barrier_wait`, `monotonic_clock_ns`, `AnnotateRWLockCreate`, `AnnotateRWLockCreateStatic`, `AnnotateRWLockDestroy`, `AnnotateRWLockAcquired`, `AnnotateRWLockReleased`, `AnnotateHappensBefore`, `AnnotateHappensAfter`.
- Key types: `__m128i`, `timespec`.
- Macros/constants: `__TSAN_TEST_H__`, `TSAN_VECTORIZE`, `ANNOTATE_RWLOCK_CREATE`, `ANNOTATE_RWLOCK_CREATE_STATIC`, `ANNOTATE_RWLOCK_DESTROY`, `ANNOTATE_RWLOCK_ACQUIRED`, `ANNOTATE_RWLOCK_RELEASED`, `ANNOTATE_HAPPENS_BEFORE`, `ANNOTATE_HAPPENS_AFTER`, `ANNOTATE_BENIGN_RACE`.
- Exercised APIs: barrier helpers, TSan annotations, TypeSanitizer aliasing cases.

## Control Flow
- Consumers include this header; helper declarations, macros, or inline utilities are then used by the individual tests at compile time.

## Dependencies
- Header dependencies are declared in the file itself: <pthread.h>, <stdlib.h>, <stdio.h>, <unistd.h>, <dlfcn.h>, <stddef.h>, <sched.h>, <stdarg.h>, "sanitizer_common/print_address.h", <sanitizer/tsan_interface.h>, <mach/mach_time.h>, <emmintrin.h>.
- The file integrates with ThreadSanitizer lit substitutions such as `%clang_tsan`, `%clangxx_tsan`, `%run`, `%deflake`, and `%env_tsan_opts` when present.

## Integration Points
- The test feeds compiler-rt ThreadSanitizer runtime behavior, especially report formatting, interceptors, synchronization modeling, or suppression logic.

## Risks
- Concurrency timing can be flaky if ordering helpers are weakened; tests commonly use barriers, joins, or `%deflake` to stabilize reports.

## Test/Build Signals
- No local `RUN` line; validation occurs through inclusion or suite-level build/test configuration.
