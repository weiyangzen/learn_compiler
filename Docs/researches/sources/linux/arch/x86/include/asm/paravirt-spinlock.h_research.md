# Research: sources/linux/arch/x86/include/asm/paravirt-spinlock.h

## Purpose
Declares the paravirtual spinlock operation table and the x86 inline wrappers that let queued spinlocks, wakeups, and vCPU-preemption checks be patched or overridden by a hypervisor.

## Important APIs/Data Structures
- `struct pv_lock_ops` groups the slowpath lock/unlock hooks, wait/kick callbacks, and the `vcpu_is_preempted` callee-save thunk.
- `pv_queued_spin_lock_slowpath()`, `pv_queued_spin_unlock()`, and `pv_vcpu_is_preempted()` route into `pv_ops_lock` using the `PVOP_*` macros and feature-gated alternatives.
- `virt_spin_lock()` is the fallback hijack path: once a static key is enabled, it retries a test-and-set loop to avoid fair-lock holder-preemption pathologies on guests without full PV spinlock support.
- `native_pv_lock_init()`, the `virt_spin_lock_key`, and the `pv_is_native_*()` helpers expose the initialization and fast-path state to the rest of locking code.

## Control Flow
Fast paths are selected in layers. Static keys decide whether the virtual spin-lock shortcut is active; alternative patching decides whether unlock/preemption checks can use native single-instruction sequences; the fallback TAS loop spins with `atomic_try_cmpxchg()` and `cpu_relax()` until it wins the lock.

## Dependencies
- Includes: `<asm/paravirt_types.h>`, `<asm/spinlock_types.h>`.
- Configuration gates visible in this header: `CONFIG_SMP`, `CONFIG_PARAVIRT_SPINLOCKS`.
- Externally supplied state or entry points referenced directly: `extern struct pv_lock_ops pv_ops_lock`, `extern void native_queued_spin_lock_slowpath(struct qspinlock *lock, u32 val)`, `extern void __pv_init_lock_hash(void)`, `extern void __pv_queued_spin_lock_slowpath(struct qspinlock *lock, u32 val)`, `extern void __raw_callee_save___pv_queued_spin_unlock(struct qspinlock *lock)`, `extern bool nopvspin`.
- Named types declared locally include `struct qspinlock`, `struct pv_lock_ops`, `struct paravirt_callee_save`, `struct paravirt_callee_save`.
- Callable surface visible from this header includes `void`, `void`, `void`, `native_queued_spin_lock_slowpath`, `__pv_init_lock_hash`, `__pv_queued_spin_lock_slowpath`, `__raw_callee_save___pv_queued_spin_unlock`, `PVOP_VCALL2`, `ALT_NOT`, `ALT_NOT`, ....

## Integration Points
- Sits directly under x86 queued spinlock code and KVM/Xen spinlock backends.
- Depends on the generic paravirt patching infrastructure from `paravirt_types.h` and on qspinlock layout from `spinlock_types.h` when SMP is enabled.

## Risks
- Locking code is latency-sensitive; a bad alternative sequence or wrong static-key state can deadlock or destroy fairness.
- The `virt_spin_lock()` fallback intentionally changes lock semantics, so edits here need to preserve the holder-preemption mitigation rationale.

## Test/Build Signals
- Coverage should include SMP builds with and without `CONFIG_PARAVIRT_SPINLOCKS`, plus guest environments where the static key toggles at runtime.
- Failures show up as hangs, pathological lock contention, or missing `vcpu_is_preempted()` optimization in guests.
