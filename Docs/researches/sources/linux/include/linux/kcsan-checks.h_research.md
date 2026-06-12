# Research: sources/linux/include/linux/kcsan-checks.h

## Purpose
`kcsan-checks.h` provides explicit Kernel Concurrency Sanitizer access checks, barrier instrumentation hooks, atomic-region annotations, scoped access assertions, and race-property assertion macros.

## Important APIs and Data Structures
Access type bits include `KCSAN_ACCESS_WRITE`, `COMPOUND`, `ATOMIC`, `ASSERT`, and `SCOPED`. Runtime APIs include `__kcsan_check_access()`, barrier hooks, enable/disable current, nestable/flat atomic begin/end, `kcsan_atomic_next()`, and `kcsan_set_access_mask()`. `struct kcsan_scoped_access` records scoped memory ranges. Public macros include read/write/read-write checks, atomic checks, `ASSERT_EXCLUSIVE_WRITER`, `ASSERT_EXCLUSIVE_ACCESS`, scoped variants, and `ASSERT_EXCLUSIVE_BITS`.

## Control Flow
When `CONFIG_KCSAN` is enabled, explicit checks call runtime code. Header-safe `kcsan_check_access` only calls into runtime for compilation units with `__SANITIZE_THREAD__`. Weak-memory barrier instrumentation either maps barriers to `__atomic_signal_fence()` or calls explicit runtime hooks. Scoped assertions use compiler cleanup attributes to end scopes automatically.

## Dependencies
This header intentionally includes only compiler attributes and types already compatible with `compiler.h`. Full runtime context is supplied elsewhere by KCSAN core.

## Integration Points
Low-level synchronization primitives, lockless algorithms, and data-race assertions use these macros to refine KCSAN behavior. `kcsan.h` includes this header for runtime context declarations.

## Risks
`__kcsan_*` functions should not be used in headers. Assertions can hide or reclassify accesses if used incorrectly. `ASSERT_EXCLUSIVE_BITS()` temporarily changes an access mask and treats the following access as atomic, so misuse can suppress real reports.

## Test/Build Signals
Build signals include KCSAN on/off, `__SANITIZE_THREAD__`, weak-memory, and ignore-atomics configurations. Runtime signals include KCSAN selftests for explicit checks, scoped access cleanup, barrier modeling, and exclusive-access assertions.
