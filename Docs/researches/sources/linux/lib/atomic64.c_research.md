# Research: sources/linux/lib/atomic64.c

## Purpose
`atomic64.c` provides a generic spinlock-backed implementation of 64-bit atomic operations for architectures without native 64-bit atomic instructions.

## Important APIs and Data Structures
- Exported helpers include `generic_atomic64_read()`, `generic_atomic64_set()`, add/sub/and/or/xor operation families, return/fetch variants, `generic_atomic64_dec_if_positive()`, `generic_atomic64_cmpxchg()`, `generic_atomic64_xchg()`, and `generic_atomic64_fetch_add_unless()`.
- `atomic64_t` is protected by a hashed lock chosen by `lock_addr()`.
- `atomic64_lock[NR_LOCKS]` contains 16 cacheline-aligned `arch_spinlock_t` entries.

## Control Flow
Each operation computes the lock bucket from the address of the `atomic64_t`, disables local interrupts, takes the arch spinlock, reads or mutates `v->counter`, releases the lock, and restores interrupts. Macro families generate the arithmetic and bitwise variants.

## Dependencies
The implementation depends on `linux/atomic.h`, arch spinlock primitives, local IRQ save/restore, cacheline constants, and exported symbol infrastructure.

## Integration Points
Architecture headers can map `atomic64_*` operations to these `generic_atomic64_*` symbols when native atomic64 support is absent. The companion `atomic64_test.c` module exercises both generic and native implementations through the public atomic API.

## Risks
- Lock hashing means unrelated atomics can share a lock and serialize.
- The code relies on disabling local IRQs to avoid lock recursion from interrupt context.
- Memory-ordering semantics must be provided by the locking discipline and wrappers in `linux/atomic.h`.
- Direct access to `v->counter` outside the atomic API would bypass the lock.

## Test/Build Signals
- Build on a target that selects generic atomic64 support.
- Run the `atomic64_test` module to validate read/set, arithmetic, bitwise, cmpxchg, xchg, add-unless, and dec-if-positive behavior.
- SMP and interrupt-context stress tests are useful because all correctness depends on the hashed lock and IRQ discipline.
