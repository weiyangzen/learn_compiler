# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/spinlock.c

## Purpose
This file provides a minimal ARM64 guest spinlock implementation for KVM selftests. It is used where guest vCPUs must coordinate shared initialization, notably GIC distributor setup.

## Important APIs/data structures
The exported APIs are `spin_lock(struct spinlock *lock)` and `spin_unlock(struct spinlock *lock)`. The underlying data structure is `struct spinlock`, whose `v` field is accessed directly by inline assembly.

## Control flow
`spin_lock()` loops using `ldaxr` to acquire exclusive ownership, waits while the lock value is nonzero, stores `1` with `stxr`, and retries if the exclusive store fails. `spin_unlock()` releases the lock with `stlr wzr`, storing zero with release semantics.

## Dependencies
This implementation depends on ARM64 exclusive load/store instructions and acquire/release memory-ordering semantics. It includes `spinlock.h` for the lock structure definition.

## Integration points
`gic.c` uses this spinlock to ensure GIC distributor initialization is performed once across guest vCPUs. Other ARM64 guest-side selftest code can reuse the same helper.

## Risks
The lock is a simple busy-wait loop with no WFE/SEV backoff, so it is suitable only for short critical sections. Correctness depends on the `struct spinlock` field size matching the `%w` assembly accesses.

## Test/build signals
Build requires ARM64 assembly support in the C compiler. Runtime validation is indirect through multi-vCPU guest tests that rely on serialized shared initialization.
