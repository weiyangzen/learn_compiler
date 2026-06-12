# Research: sources/linux/include/linux/spinlock_rt.h

## Purpose
This header supplies the regular `spinlock_t` API for `CONFIG_PREEMPT_RT`. It maps regular spinlocks to RT lock operations that can sleep or provide priority inheritance, while raw spinlocks remain the non-sleeping low-level primitive.

## Important APIs/Data Structures
Important symbols include `__rt_spin_lock_init()`, `spin_lock_init()`, `local_spin_lock_init()`, `rt_spin_lock()`, `rt_spin_lock_nested()`, `rt_spin_lock_nest_lock()`, `rt_spin_unlock()`, `rt_spin_trylock()`, `rt_spin_trylock_bh()`, and regular `spin_lock*()`/`spin_unlock*()` wrappers. The data structure is `spinlock_t`, backed by the RT-specific fields from `spinlock_types.h`.

## Control Flow
Initialization routes through `__rt_spin_lock_init()` with per-CPU/local metadata. Lock wrappers call RT lock functions while IRQ and BH variants disable/restore the relevant interrupt context around those calls. Trylock variants preserve the regular API shape and return acquisition status. Contention reporting is stubbed to zero.

## Dependencies
It depends on PREEMPT_RT spinlock type definitions, lockdep keys, IRQ/BH/preemption helpers, and RT mutex-style implementation functions defined outside this header.

## Integration Points
`spinlock.h` includes this header for `CONFIG_PREEMPT_RT`. It is the boundary where generic kernel `spin_lock()` callers receive RT semantics without changing source code, while code requiring hard non-sleeping behavior must use `raw_spinlock_t`.

## Risks
Code that assumes a regular spinlock is always non-sleeping can break on RT. Using regular spinlocks in hard IRQ/NMI-like contexts, relying on raw contention signals, or mixing raw and RT lock ordering can introduce latency bugs or deadlocks.

## Test/Build Signals
Build with `CONFIG_PREEMPT_RT` and lockdep. Runtime signals include RT lockdep reports, IRQ/BH state balance, priority-inheritance behavior under contention, and audits that hard interrupt paths use raw locks where required.
