# Research: sources/linux/arch/alpha/include/asm/atomic.h

## Purpose
`atomic.h` implements Alpha architecture atomic integer and 64-bit atomic primitives using Alpha load-locked/store-conditional instructions. It underpins reference counts, counters, and lock-free update patterns in the kernel.

## Important APIs/data structures
- Basic accessors: `arch_atomic_read/set`, `arch_atomic64_read/set`.
- Macro-generated ops for add/sub/and/andnot/or/xor across 32-bit and 64-bit atomics.
- Return/fetch variants: `arch_atomic_*_return_relaxed`, `arch_atomic_fetch_*_relaxed`, 64-bit equivalents.
- Special helpers: `arch_atomic_fetch_add_unless`, `arch_atomic64_fetch_add_unless`, `arch_atomic64_dec_if_positive`.
- Memory-order hooks: `__atomic_acquire_fence`, `__atomic_post_full_fence` and explicit `smp_mb()` placement.

## Control flow
Each operation spins in an LL/SC retry loop: load current value (`ldl_l`/`ldq_l`), compute the new value, attempt conditional store (`stl_c`/`stq_c`), and branch to a restart subsection on failure. Fetch/add-unless helpers insert conditional branches that skip the store when the sentinel value is observed. Barrier placement is conservative: the relaxed primitives already perform `smp_mb()` after the LL/SC sequence, and higher-order generic wrappers build stronger semantics on top.

## Dependencies
- `linux/types.h` for atomic types.
- `asm/barrier.h` and `asm/cmpxchg.h` for memory ordering and related atomic infrastructure.
- Kernel generic atomic framework that expects these `arch_*` hooks.

## Integration points
- Included by generic atomic APIs used across the Alpha kernel.
- Relies on Alpha instruction semantics and generic kernel wrappers to expose acquire/release/full-order variants.

## Risks
- The file’s comment notes Alpha’s weak ordering requires deliberate fence strategy; incorrect barrier tuning would cause subtle SMP bugs.
- LL/SC retry loops can livelock under extreme contention, which is normal for this style but still a scalability concern.
- The explicit use of inline assembly means compiler constraints must remain accurate.

## Test/build signals
- Successful compilation of generic atomic users on Alpha is the primary build signal.
- Runtime confidence depends on SMP stress paths, refcount-heavy subsystems, and lock-free algorithms behaving correctly on Alpha’s memory model.
