# Research: sources/linux/arch/loongarch/kernel/paravirt.c

## Purpose
Implements LoongArch KVM paravirtualization hooks for IPIs, steal time accounting, reboot cleanup, and spinlock/static-key enablement.

## Important APIs/data structures
- `kvm_para_available()` and `kvm_arch_para_features()` detect KVM and cache feature bits.
- `pv_ipi_init()` can replace `mp_ops` IPI methods with hypercall-based implementations.
- `pv_time_init()` enables per-CPU `struct kvm_steal_time` support and updates the `pv_steal_clock` static call.
- Static keys `virt_preempt_key`, `virt_spin_lock_key`, `paravirt_steal_enabled`, and `paravirt_steal_rq_enabled` gate fast paths.

## Control flow
- Hypervisor detection checks CPUCFG signature and only recognizes KVM.
- If KVM advertises IPI support, the code saves native SMP ops and installs hypercall-backed single and masked IPI senders while keeping native boot-CPU IPIs.
- Steal-time enablement validates the per-CPU shared page fits within one physical page, notifies KVM with `KVM_HCALL_FUNC_NOTIFY`, registers reboot cleanup, and installs CPU hotplug callbacks to enable/disable steal time on each CPU.
- Optional KVM preempt support turns on a static branch so scheduler code can use paravirtualized preemption behavior.

## Dependencies
- KVM paravirt headers and hypercall definitions, jump labels, static calls, reboot notifiers, SMP ops, and per-CPU irq statistics.
- Time initialization in `time.c` invokes `pv_time_init()`, and SMP setup in `smp.c` invokes `pv_ipi_init()` and later `pv_spinlock_init()`.

## Integration points
- Overrides `mp_ops` at boot, so the rest of the SMP code transparently uses paravirtual IPIs.
- Supplies the steal clock backend for scheduler accounting and optionally rq steal accounting.
- Reboot notifier ensures KVM shared structures are detached before reset.

## Risks
- IPI coalescing logic assumes cluster-size constraints and correct CPU logical mapping; bugs would drop or misroute IPIs.
- Steal-time shared memory must be page-contained and stable; otherwise the hypervisor sees invalid state.
- Feature probing is KVM-specific rather than generic hypervisor abstraction.

## Test/build signals
- Informational boot logs state whether paravirtual steal time is active and whether preempt support is enabled.
- Functional signals include working inter-CPU calls under KVM guests and sane steal-time accounting in scheduler statistics.
