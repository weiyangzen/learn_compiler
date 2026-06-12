# Research: sources/linux/include/linux/atomic.h

## Purpose
This header assembles machine-independent atomic operation support by including architecture primitives, defining conditional-read helpers, defining default memory-ordering fences, and then layering generated fallback, long, and instrumented atomic APIs.

## Important APIs and Data Structures
`atomic_cond_read_acquire()` and `atomic_cond_read_relaxed()` wait on `atomic_t.counter` with acquire or relaxed semantics; 64-bit variants do the same for `atomic64_t.counter`. Default fence macros map acquire, release, pre-full, and post-full atomic fences to `smp_mb__after_atomic()` or `smp_mb__before_atomic()` unless an architecture overrides them. Internal wrappers `__atomic_op_acquire()`, `__atomic_op_release()`, and `__atomic_op_fence()` build ordered variants on top of relaxed operations. The header then includes `atomic-arch-fallback.h`, `atomic-long.h`, and `atomic-instrumented.h`.

## Control Flow
Ordered wrapper macros execute relaxed atomic operations with explicit barriers before and/or after, depending on acquire, release, or full semantics. Conditional reads delegate to `smp_cond_load_*` until the caller-provided condition becomes true.

## Dependencies
It includes `linux/types.h`, `asm/atomic.h`, and `asm/barrier.h`, then generated Linux atomic headers. It relies on architecture-provided atomic types and operations, barrier definitions, and optional architecture fence overrides.

## Integration Points
This is a core concurrency header used throughout the kernel. It connects architecture atomic primitives to the generic atomic API, KCSAN/instrumented variants, atomic-long wrappers, and memory-barrier semantics documented for Linux.

## Risks
Memory ordering is subtle: failed `cmpxchg_acquire` does not provide ordering, and acquire/release semantics apply only to the load/store portion of compound operations as documented. Architecture overrides must be correct or all higher-level atomics inherit broken ordering. Conditional reads assume direct access to `.counter` layout.

## Test and Build Signals
Build signals include all architectures compiling their atomic implementations through these generic layers. Runtime validation requires memory-model litmus tests, atomic API selftests, race detection/instrumentation builds, and architecture-specific stress tests for acquire/release/full ordering.
