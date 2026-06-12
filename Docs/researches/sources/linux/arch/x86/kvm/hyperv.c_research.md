# Research: sources/linux/arch/x86/kvm/hyperv.c

## Purpose
This file is KVM's main Hyper-V emulation implementation for x86. It handles Hyper-V MSRs, hypercalls, SynIC state, synthetic timers, TSC reference page setup, Hyper-V CPUID exposure, userspace exits for Hyper-V services, and Hyper-V-specific IRQ routing/eventfd plumbing.

## Important APIs/data structures
- `struct kvm_hv`, `struct kvm_vcpu_hv`, `struct kvm_vcpu_hv_synic`, `struct kvm_vcpu_hv_stimer`, and the local `struct kvm_hv_hcall` hold VM-wide and vCPU Hyper-V state.
- MSR entry points are `kvm_hv_set_msr_common()` and `kvm_hv_get_msr_common()`, split into partition-wide handlers (`kvm_hv_set_msr_pw()`, `kvm_hv_get_msr_pw()`) and per-vCPU handlers (`kvm_hv_set_msr()`, `kvm_hv_get_msr()`).
- Hypercall entry is `kvm_hv_hypercall()`, with helpers for TLB flush hypercalls, IPI hypercalls, signal-event handling, XMM fast-hypercall input, and userspace completion.
- SynIC helpers include `synic_set_msr()`, `synic_get_msr()`, `synic_set_irq()`, `kvm_hv_synic_set_irq()`, `kvm_hv_synic_send_eoi()`, and vector bitmap maintenance via `synic_update_vector()`.
- Synthetic timer helpers include `stimer_set_config()`, `stimer_set_count()`, `stimer_start()`, `stimer_expiration()`, and `kvm_hv_process_stimers()`.
- TSC page logic is centered on `compute_tsc_page_parameters()`, `kvm_hv_setup_tsc_page()`, and `kvm_hv_request_tsc_page_update()`.

## Control flow
- vCPU/VM lifecycle starts with `kvm_hv_init_vm()`, `kvm_hv_vcpu_init()`, SynIC/timer initialization, and ends in `kvm_hv_vcpu_uninit()`/`kvm_hv_destroy_vm()`.
- Guest MSR accesses first validate Hyper-V enablement and CPUID policy, then dispatch either to partition-wide state or per-vCPU state depending on `kvm_hv_msr_partition_wide()`.
- SynIC SINT writes update atomic SINT state, recalculate handled-vector and auto-EOI bitmaps, and request IOAPIC scanning so EOI interception matches new routing.
- Synthetic timers are armed by MSR writes, mark themselves pending from hrtimer callbacks, and are completed in vCPU context by `kvm_hv_process_stimers()`, which either posts SynIC messages or injects direct LAPIC interrupts.
- Hypercalls decode guest register state, validate reserved bits, optional XMM input, and CPUID-gated availability, then either complete in-kernel or exit to userspace with `KVM_EXIT_HYPERV`.
- TLB flush hypercalls build vCPU masks or nested-vCPU masks, enqueue per-vCPU flush work into KFIFOs, and request `KVM_REQ_HV_TLB_FLUSH`.

## Dependencies
- Internal KVM subsystems: LAPIC, IOAPIC, MMU/TDP, x86 ops, CPUID, Xen coexistence, FPU helpers, guest memory accessors, IRQ routing, and request delivery.
- Linux primitives: `mutex`, `spinlock`, `atomic`, `hrtimer`, `kfifo`, `idr`, `eventfd`, `srcu`, and tracepoints.
- Architecture headers: `asm/mshyperv.h`, APIC definitions, and Hyper-V TLFS-facing MSR/CPUID definitions.

## Integration points
- `irq.c` installs Hyper-V IRQ routing entries and calls `kvm_hv_irq_routing_update()`.
- LAPIC/EOI paths consult SynIC vector state through helpers declared in `hyperv.h`.
- Nested virtualization and TDP flushing interact with `kvm_hv_vcpu_flush_tlb()` and nested Hyper-V post-flush synthetic VM exits.
- Userspace VMMs see `KVM_EXIT_HYPERV` for hypercalls, SynIC configuration exits, SynDbg operations, Hyper-V crash notification, reset requests, and `KVM_HYPERV_EVENTFD` management through `kvm_vm_ioctl_hv_eventfd()`.
- CPUID exposure is surfaced through `kvm_get_hv_cpuid()`.

## Risks
- The file mixes VM-wide and vCPU-local Hyper-V state; incorrect locking around `hv_lock`, APICv inhibition, or TLB-flush FIFOs would cause hard-to-debug races.
- SynIC AutoEOI disables APICv for the VM, so incorrect bitmap tracking can silently affect interrupt performance or correctness.
- TSC page handling is fragile around migration and reenlightenment semantics; the code explicitly marks the page broken or suppresses updates when emulation is active.
- Hypercall input validation is security-sensitive because it consumes guest memory/XMM state and can target many vCPUs.
- Nested flush/IPI handling relies on best-effort matching of L2 vCPUs to current L1 carriers and intentionally tolerates races by falling back to broader flushing.

## Test/build signals
- `#ifdef CONFIG_KVM_HYPERV` gates the whole feature set.
- Multiple `BUILD_BUG_ON()` and `WARN_ON_ONCE()` checks defend structure layout assumptions, sparse-bank sizing, FIFO writes, and index bounds.
- Rich `trace_kvm_hv_*` tracepoints exist for MSRs, SynIC IRQs, timers, TLB flushes, IPIs, and hypercalls.
- Exported symbols such as `kvm_hv_assist_page_enabled()`, `kvm_hv_get_assist_page()`, and the public MSR/hypercall entry points indicate cross-file linkage expectations.
