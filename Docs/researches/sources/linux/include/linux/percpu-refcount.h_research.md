# Research: sources/linux/include/linux/percpu-refcount.h

## Purpose
Defines the per-CPU reference-counting API, which provides fast per-CPU get/put operations during normal operation and switches to an atomic counter for shutdown and zero detection.

## Important APIs/Data Structures
`struct percpu_ref` stores a pointer with low-bit state flags plus a `percpu_ref_data` pointer. `struct percpu_ref_data` holds the atomic count, release and confirm callbacks, mode flags, RCU head, and backpointer. Flags include `__PERCPU_REF_ATOMIC`, `__PERCPU_REF_DEAD`, and init flags for atomic/dead/reinitializable refs. External APIs initialize, exit, switch modes, kill, resurrect, reinit, and query zero state. Inline APIs implement `percpu_ref_get*()`, `tryget*()`, `put*()`, and `percpu_ref_is_dying()`.

## Control Flow
Fast paths enter an RCU read-side critical section, call `__ref_is_percpu()` to determine mode, then update current-CPU storage or the atomic count. Shutdown calls `percpu_ref_kill*()`, which switches to atomic mode, aggregates per-CPU references, marks the ref dead, and enables release-on-zero semantics.

## Dependencies
It depends on atomics, per-CPU operations, RCU, GFP allocation, and memory-ordering primitives such as `READ_ONCE()` and release-store pairing in the implementation.

## Integration Points
Used by subsystems with high-frequency lifetime references and two-stage teardown, such as I/O contexts or block-layer objects.

## Risks
Callers must kill before dropping the initial reference, and must provide their own RCU grace periods when object lookup is RCU-protected. `tryget_live()` may still succeed until kill confirmation. Pointer low-bit encoding requires aligned per-CPU pointers and careful masking.

## Test/Build Signals
Tests should cover init flags, fast get/put, mode switching, kill confirmation, reinit/resurrect, release callback invocation, and races between tryget and kill under RCU.
