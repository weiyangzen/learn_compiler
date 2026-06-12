# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_arena_spin_lock.h

## Purpose
Provides shared definitions used by nearby BPF selftest programs. It centralizes macros, constants, inline helpers, or local type shims so individual BPF objects can compile against stable test-facing names.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: `encode_tail`, `grab_mcs_node`, `xchg_tail`, `clear_pending`, `clear_pending_set_locked`, `set_locked`, `arena_fetch_set_pending_acquire`, `arena_spin_trylock`, `arena_spin_lock_slowpath`, `arena_spin_unlock`; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `__qspinlock`, `qspinlock`, `arena_mcs_spinlock`, `arena_qnode`. Helper/kfunc calls observed: `bpf_assert_range`, `bpf_get_smp_processor_id`, `bpf_local_irq_restore`, `bpf_local_irq_save`, `bpf_preempt_disable`, `bpf_preempt_enable`, `bpf_printk`.

## Control Flow
Execution enters through the declared BPF sections and flows through `encode_tail`, `grab_mcs_node`, `xchg_tail`, `clear_pending`, `clear_pending_set_locked`, `set_locked`, `arena_fetch_set_pending_acquire`, `arena_spin_trylock`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf_atomic.h`. Defined macros: `BPF_ARENA_SPIN_LOCK_H`, `arch_mcs_spin_lock_contended_label`, `arch_mcs_spin_unlock_contended`, `EBUSY`, `EOPNOTSUPP`, `ETIMEDOUT`, `__arena`, `arena_spinlock_t`, `_Q_MAX_NODES`, `_Q_PENDING_LOOPS`, `_Q_MAX_CPUS`, `_Q_SET_MASK`; plus 19 more. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Included directly by listed BPF selftest sources; it has no standalone attach point but affects compilation, verifier expectations, and generated BTF for consumers.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
BPF object compilation plus the matching selftest subcase is the practical signal.
