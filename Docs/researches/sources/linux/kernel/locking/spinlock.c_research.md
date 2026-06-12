# Research: sources/linux/kernel/locking/spinlock.c

## Purpose
Provides out-of-line raw spinlock and raw rwlock API functions for SMP and debug configurations, plus preemption-friendly generic lockbreak loops when selected.

## Important APIs/Data Structures
- Exports `_raw_spin_*` try/lock/unlock variants, `_raw_read_*` and `_raw_write_*` variants on non-RT, nested spin/write variants under lockdep, `in_lock_functions()`, and RT softirq lockdep assertion helper when configured.
- `BUILD_LOCK_OPS()` generates preemption-friendly contended loops for spin, read, and write operations when `CONFIG_GENERIC_LOCKBREAK` is active and lockdep constraints allow it.
- `__mmiowb_state` per-CPU state is exported when `CONFIG_MMIOWB` needs a generic definition.

## Control Flow
- Most functions are thin noinline wrappers around `__raw_*` inline operations from public spinlock/rwlock API headers, emitted only when the corresponding `CONFIG_INLINE_*` option is disabled.
- Generic lockbreak loops disable preemption, try the lock, re-enable preemption on failure, and call architecture relax hooks before retrying.
- IRQ-save and BH variants preserve their required interrupt/softirq state semantics around the raw lock operation.
- `in_lock_functions()` checks whether an address falls in linker-defined `__lock_text` boundaries.

## Dependencies
- Depends on public spinlock API headers, preemption and interrupt controls, architecture raw lock operations, debug lock infrastructure, export machinery, and optional MMIO write-barrier state.
- Non-RT guard excludes raw rwlock wrappers when PREEMPT_RT substitutes rwlocks elsewhere.

## Integration Points
- Provides symbol exports for architectures/configurations that do not inline raw lock operations.
- Profiling and architecture stack unwinding may treat these lock functions specially.
- Lockdep nested APIs annotate dependency subclasses and nesting locks.

## Risks
- Raw spinlock functions have strict context semantics; wrapper changes can alter interrupt/preemption behavior globally.
- Generic lockbreak cannot be used when lockdep assumes interrupts stay disabled during acquisition.
- PREEMPT_RT conditionals must keep raw rwlock and RT rwlock substitution APIs from conflicting.
- Address range logic in `in_lock_functions()` depends on linker script symbols.

## Test/Build Signals
- Build combinations of `CONFIG_INLINE_*`, `CONFIG_GENERIC_LOCKBREAK`, `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_PREEMPT_RT`, and `CONFIG_MMIOWB`.
- Run lockdep, interrupt/BH context tests, raw spinlock stress, and architecture profiling sanity checks.
- Symbol export availability is a build/link signal for modules using out-of-line raw lock functions.
