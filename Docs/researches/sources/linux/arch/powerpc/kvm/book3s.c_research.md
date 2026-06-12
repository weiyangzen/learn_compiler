# Research: sources/linux/arch/powerpc/kvm/book3s.c

## Purpose
This is the common Book3S KVM core for PowerPC. It provides shared interrupt-queueing logic, guest address translation helpers, register get/set ioctls, vCPU and VM lifecycle wrappers, hypercall helpers for logical cache-inhibited MMIO, and module init/exit glue that delegates mode-specific work through `kvm->arch.kvm_ops`.

## Important APIs/data structures
Key exported functions include `kvmppc_book3s_queue_irqprio()`, `kvmppc_core_queue_*()` interrupt helpers, `kvmppc_core_prepare_to_enter()`, `kvmppc_gpa_to_pfn()`, `kvmppc_xlate()`, `kvmppc_load_last_inst()`, `kvmppc_set_msr()`, `kvmppc_h_logical_ci_load()`, and `kvmppc_h_logical_ci_store()`. Important state lives in `vcpu->arch.pending_exceptions`, `vcpu->arch.external_oneshot`, stats tables, and the `kvm_ops` method table inside `kvm->arch`.

## Control flow
Pending exception bits are queued by the `kvmppc_core_queue_*()` helpers and consumed by `kvmppc_core_prepare_to_enter()`, which walks priorities, checks delivery conditions such as `MSR_EE` and critical sections, injects the selected interrupt, and clears or preserves the pending bit according to interrupt semantics. The ioctl layer mostly does thin vCPU load/put wrappers around `kvm_ops` hooks, while generic register paths fall back to local switch statements when the sub-architecture does not handle a register ID. `kvmppc_xlate()` dispatches either to the current MMU implementation or to a real-mode direct map, and the logical CI load/store helpers route hypercalls onto the KVM MMIO bus under SRCU.

## Dependencies
The file depends on generic KVM core types, PowerPC register and MMU helpers, XICS/XIVE interrupt-controller hooks, and the Book3S-specific method table defined elsewhere. It includes local headers `book3s.h` and `trace.h`, and several paths are gated by `CONFIG_KVM_XICS`, `CONFIG_KVM_XIVE`, `CONFIG_VSX`, and `CONFIG_PPC64`.

## Integration points
Every Book3S mode uses this file because it is the shared adapter between generic KVM entry points and PR/HV-specific implementations. It hands off to `kvm_ops` for vCPU run, memory-slot maintenance, interrupt injection, register handling, and dirty-log retrieval. It also owns module registration, device-op registration for XICS/XIVE, and the shared vm/vcpu stats description arrays that userspace can read.

## Risks
Because this file sits above both PR and HV backends, changes can easily break one mode while appearing correct in another. The pending-interrupt bookkeeping is subtle, especially for decrementer and external interrupts that are not always auto-cleared. The register switch tables are also ABI-sensitive because they define userspace-visible `KVM_REG_PPC_*` behavior.

## Test/build signals
Useful signals are successful Book3S 32-bit and 64-bit builds plus runtime validation of vCPU register ioctls, MMIO hypercalls, interrupt injection, and dirty-log delegation. The module init path should register the expected IRQchip device ops under `CONFIG_KVM_XICS` and `CONFIG_KVM_XIVE`, and stats consumers should still see the published vm/vcpu stat descriptors.
