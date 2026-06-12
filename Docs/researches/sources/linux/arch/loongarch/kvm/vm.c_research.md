# Research: sources/linux/arch/loongarch/kvm/vm.c

## Purpose
This file implements VM-level initialization, destruction, capability reporting, feature exposure, and irqchip presence checks for LoongArch KVM VMs.

## Important APIs/Data Structures
Key functions are `kvm_arch_init_vm()`, `kvm_arch_destroy_vm()`, `kvm_vm_ioctl_check_extension()`, `kvm_arch_vm_ioctl()`, `kvm_vm_ioctl_irq_line()`, and `kvm_arch_irqchip_in_kernel()`. Important state lives in `kvm->arch`, including `pgd`, `phyid_map`, `kvm_features`, `pv_features`, `gpa_size`, `root_level`, `invalid_ptes[]`, and `pte_shifts[]`.

## Control Flow
VM creation allocates the GPA root page table and CPUID map, initializes VMCS references, derives supported hardware and paravirtual features, and computes stage-2 geometry from `cpu_vabits` and `CONFIG_PGTABLE_LEVELS`. Userspace capability queries are answered through a mix of generic constants and VM-specific feature attributes. IRQ-line ioctls forward into the generic KVM IRQ routing layer only when all required in-kernel irqchip devices are present.

## Dependencies
It depends on `mmu.c` for `kvm_pgd_alloc()`, on `main.c` for VMCS setup, on CPU feature flags for LSX/LASX/LBT/PTW/MSGINT/PMU support, and on irqchip backends for the “in-kernel irqchip” predicate. It also consumes generic KVM VM stats infrastructure.

## Integration Points
This file is the VM-facing counterpart to `vcpu.c`: userspace creates a VM, checks extensions here, configures irqchips and features, then creates vCPUs that consume the initialized VM state. Feature bits set here are later visible through vCPU attributes and hypercall handling.

## Risks
Feature advertising must match what the backend actually implements. Over-advertising a CPU or PV feature produces guest-visible ABI breakage. The CPUID map allocation and GPA geometry computed here are also prerequisites for correct interrupt routing and MMU behavior elsewhere.

## Test/Build Signals
The VM stats descriptor/header are local build/runtime signals. Functional checks include successful VM creation/destruction, correct extension answers, correct feature-attribute exposure, and proper rejection of IRQ injection before all irqchip devices exist.
