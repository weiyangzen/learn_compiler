# Research: sources/linux/arch/loongarch/kvm/vcpu.c

## Purpose
This file is the core LoongArch KVM vCPU implementation. It manages the vCPU run loop, request processing, CSR and register ioctls, CPUID and paravirtual feature state, timer integration, PMU/FPU/vector/LBT ownership, and load/put context switching around guest execution.

## Important APIs/Data Structures
High-value entry points include `kvm_arch_vcpu_ioctl_run()`, `kvm_arch_vcpu_create()`, `kvm_arch_vcpu_destroy()`, `kvm_arch_vcpu_load()`, `kvm_arch_vcpu_put()`, `kvm_arch_vcpu_ioctl()`, `kvm_arch_vcpu_ioctl_get_regs()`, `kvm_arch_vcpu_ioctl_set_regs()`, `kvm_vcpu_ioctl_interrupt()`, and `kvm_get_vcpu_by_cpuid()`. Important structures are `struct kvm_vcpu`, `struct loongarch_csrs`, `struct kvm_context`, `struct kvm_steal_time` cache state, and the arch-specific `aux_inuse` flags for PMU/FPU/LSX/LASX/LBT state.

## Control Flow
The run path starts by completing deferred MMIO/IOCSR/hypercall exits, then loads the vCPU, activates signal masking, and calls `kvm_pre_enter_guest()`. That helper checks pending work, injects interrupts/exceptions, refreshes VPID, handles late requests like TLB flush or auxiliary-unit load, and only then hands control to `enter_guest`. Guest exits return through `kvm_handle_exit()` and either re-enter or unwind back to userspace. Separate ioctl paths expose CSR/CPUCFG/LBT/KVM registers and vCPU attributes, while load/put paths synchronize hardware CSR state, timer state, and lazy auxiliary contexts.

## Dependencies
This file depends on nearly every other KVM file in the set: `exit.c` for fault handling, `main.c` for CSR flagging and VPID policy, `timer.c`, `interrupt.c`, `tlb.c`, `trace.h`, and the world-switch assembly helpers from `switch.S`. It also depends on generic KVM APIs for requests, SRCU, dirty rings, and userspace ioctl marshalling.

## Integration Points
Userspace interacts with this file through `KVM_RUN`, register ioctls, device attrs, MP-state ioctls, guest debug, FPU state ioctls, and interrupt injection. It also bridges paravirtual features negotiated at VM level into per-vCPU behavior such as steal-time/preemption tracking and PV hypercalls.

## Risks
This is the other highest-risk file in the backend besides `mmu.c` and `switch.S`. It has to preserve CSR coherency across load/put, avoid leaking host PMU/FPU/vector state, maintain unique guest CPUID mappings, and handle concurrent requests without entering with stale state. The amount of state multiplexed through `aux_inuse` means ordering bugs can produce latent corruption rather than immediate crashes.

## Test/Build Signals
The per-vCPU stats header and descriptors defined here are direct runtime signals. Functional validation includes stable guest entry/exit, correct save/restore of CSR/FPU/vector state, correct ioctl semantics, proper CPUID uniqueness enforcement, and correct PV steal-time/preemption behavior.
