# Research: sources/linux/arch/riscv/kvm/vm.c

## Purpose
Implements RISC-V-specific KVM VM lifecycle, IRQ routing, MSI injection hooks, and capability reporting.

## Important APIs/data structures
- `kvm_arch_init_vm()` / `kvm_arch_destroy_vm()`: architecture VM create/destroy hooks.
- IRQ routing helpers `kvm_vm_ioctl_irq_line()`, `kvm_set_msi()`, `kvm_set_routing_entry()`, `kvm_arch_set_irq_inatomic()`.
- Capability handlers `kvm_vm_ioctl_check_extension()` and `kvm_vm_ioctl_enable_cap()`.
- `kvm_vm_stats_desc` / `kvm_vm_stats_header`: VM statistics metadata.

## Control flow
- VM init allocates guest-stage page tables, initializes VMID state, AIA state, and guest timer conversion state.
- IRQ routing is accepted only when an in-kernel irqchip exists, then delegated to AIA injectors.
- Capability queries report support for standard KVM facilities plus RISC-V GPA-bit sizing.
- `ENABLE_CAP(KVM_CAP_VM_GPA_BITS)` chooses page-table depth based on requested GPA width, but only before vCPU creation and memory slot population.

## Dependencies
- Guest-stage MMU helpers, VMID management, AIA irqchip support, and guest timer initialization.
- Generic KVM routing and VM statistics infrastructure.

## Integration points
- Userspace VMM VM creation flows rely on these hooks before any vCPU runs.
- AIA is the central interrupt backend for routed IRQs and MSIs.

## Risks
- `kvm_arch_destroy_vm()` explicitly destroys vCPUs and AIA state but does not free PGD/VMID-visible resources here; teardown expectations rely on other KVM layers.
- GPA-bit selection is constrained by current build and maximum guest-stage page-table depth.

## Test/build signals
- Runtime signals include successful VM creation, irqchip-based interrupt injection, and correct KVM capability reporting for userspace.
