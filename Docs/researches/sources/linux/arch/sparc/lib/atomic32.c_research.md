# Research: sources/linux/arch/sparc/lib/atomic32.c

## Purpose
Software-backed 32-bit `atomic_t` implementation for SPARC32, using a small hash of spinlocks instead of hardware compare-and-swap loops.

## Important APIs/Data Structures
- Exported APIs include `arch_atomic_*`, `arch_atomic_fetch_*`, `arch_atomic_xchg`, `arch_atomic_cmpxchg`, `arch_atomic_fetch_add_unless`, bit helpers such as `sp32___set_bit`, and typed `__cmpxchg_*` / `__xchg_u32` helpers.
- Important data structures are `__atomic_hash[]`, the `ATOMIC_HASH()` macro, and the `atomic_t` / typed scalar pointers passed into the helpers.

## Control Flow
The generated helpers all follow the same pattern: hash the target address to a spinlock, disable interrupts while the lock is held, read/modify/write the target value, and return either the old or new value depending on the API family. The bit helpers and typed compare-exchange helpers reuse the same locking scheme.

## Dependencies
Dependencies are `linux/atomic.h`, `linux/spinlock.h`, and `linux/module.h`. The SMP/non-SMP split changes whether a hashed lock table or a single dummy spinlock is used. Build-visible context: `obj-$(CONFIG_SPARC32) += atomic32.o`

## Integration Points
This is the SPARC32 backend that satisfies the Linux atomic API when the architecture cannot or does not want to use inline hardware atomics.

## Risks
The obvious tradeoff is scalability: unrelated addresses can hash to the same lock, and every operation disables interrupts while holding the spinlock. Correctness also depends on every caller using the same hash discipline.

## Test/Build Signals
The source is 197 lines long and exposes 14 locally visible symbol(s). Observable implementation traits in the file are register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
