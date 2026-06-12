# Research: sources/linux/arch/x86/kernel/kvm.c

## Purpose
This file implements the x86 KVM guest paravirtual backend outside of the clocksource path. It detects KVM, exposes supported paravirt features, configures async page faults, steal time, PV EOI, PV IPIs, PV TLB flush, PV spinlocks, reboot/crash shutdown handling, SEV/TDX-related platform setup, and CPU hotplug/suspend integration for a KVM guest.

## Important APIs/data structures
- Detection and hypervisor descriptor:
  - `kvm_cpuid_base()`, `kvm_para_available()`, `kvm_arch_para_features()`, `kvm_arch_para_hints()`
  - `const struct hypervisor_x86 x86_hyper_kvm`
- Async PF state:
  - static key `kvm_async_pf_enabled`
  - per-CPU `apf_reason`
  - `struct kvm_task_sleep_node` and `async_pf_sleepers[]`
  - `kvm_async_pf_task_wait_schedule()`, `kvm_async_pf_task_wake()`, `__kvm_handle_async_pf()`, `sysvec_kvm_asyncpf_interrupt`
- Steal time / PV EOI / per-CPU init:
  - per-CPU `steal_time`, per-CPU `kvm_apic_eoi`
  - `kvm_register_steal_time()`, `kvm_guest_apic_eoi_write()`, `kvm_guest_cpu_init()`, `kvm_guest_cpu_offline()`
- SMP/PV optimizations:
  - `kvm_flush_tlb_multi()`, `kvm_send_ipi_mask()`, `kvm_smp_send_call_func_ipi()`, `kvm_spinlock_init()`
- Lifecycle hooks:
  - `kvm_guest_init()`, `kvm_init_platform()`, CPU hotplug, syscore suspend/resume, reboot notifier, crash shutdown.

## Control flow
Detection begins with CPUID signature checks. `kvm_init_platform()` runs early, resets or enables encrypted/shared GPA mappings for memory-encryption guests, initializes `kvmclock`, wires APIC post-init, and forces guest MTRR state. Later, `kvm_guest_init()` registers reboot and syscore hooks, initializes async-PF hash buckets, enables feature-specific callbacks and static keys, installs the async PF interrupt vector, registers hotplug callbacks, and disables the hard lockup detector. Each CPU coming online runs `kvm_guest_cpu_init()`, which programs MSRs for async PF delivery, PV EOI, and steal time. Async page faults arriving as exceptions are handled by `__kvm_handle_async_pf()`, which validates flags and sleeps the task on a tokenized hash entry until the host signals completion; completions arriving via hypervisor callback interrupt wake sleepers and ACK the MSR. SMP paths optionally replace TLB flush, IPI send, and spinlock operations with KVM-aware implementations based on advertised features.

## Dependencies
- KVM CPUID/MSR/hypercall ABI from `linux/kvm_para.h` and x86 MSR headers.
- x86 APIC, trap, TLB, CPU hotplug, syscore, reboot, and paravirt frameworks.
- Optional memory-encryption/EFI support for SEV live migration and page-encryption status hypercalls.
- Shared clock support from `kvmclock.c`.

## Integration points
- Registered as the generic x86 hypervisor backend through `x86_hyper_kvm`.
- Exports symbols consumed by KVM guest modules and generic paravirt code.
- Hooks into APIC callbacks, MMU pv ops, SMP ops, qspinlock pv ops, and haltpoll support.
- Works alongside `kvmclock.c`, which handles the paravirtual clocksource and wallclock.

## Risks
- Async PF handling treats host mistakes as fatal, panicking if injections occur with interrupts disabled or in kernel mode.
- Feature enablement is heavily conditional; subtle CPUID or hint differences materially change guest behavior.
- CPU offline/shutdown ordering matters because the host keeps writing to registered shared-memory structures until MSRs are cleared.
- Memory-encryption guests rely on correct decrypted/shared mapping of per-CPU structures and GPA status notifications; mistakes can corrupt host/guest coordination.

## Test/build signals
- Boot logs should show enabled PV features such as remote TLB flush, sched yield, PV IPIs, or spinlocks.
- KVM CPUID detection and `pv_info.name = "KVM"` are basic activation signals.
- Runtime validation includes async PF sleep/wake behavior, steal-time reporting, suspend/resume, hotplug, and reboot/kexec shutdown paths.
