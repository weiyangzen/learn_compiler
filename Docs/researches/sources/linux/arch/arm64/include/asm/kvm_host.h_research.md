# Research: sources/linux/arch/arm64/include/asm/kvm_host.h

## Purpose
Defines the main arm64 KVM in-kernel object model: VM/vCPU feature flags, stage-2 MMU state, protected-VM bookkeeping, sysreg enums, CPU context layout, and a large set of architecture-specific declarations shared across the arm64 KVM implementation.

## Important APIs/Data Structures
Important data structures include `struct kvm_hyp_memcache`, `struct kvm_vmid`, `struct kvm_s2_mmu`, `struct kvm_smccc_features`, `struct kvm_protected_vm`, `struct kvm_mpidr_data`, `struct kvm_arch`, `struct kvm_vcpu_fault_info`, `enum vcpu_sysreg`, `struct kvm_sysreg_masks`, `struct kvm_cpu_context`, and `struct cpu_sve_state`. Important helpers include memcache push/pop/topup/free routines, `kvm_mpidr_index()`, sysreg mask accessors, and numerous feature/request/flag constants.

## Control Flow
This header does not implement the run loop, but it defines the state that every arm64 KVM path mutates. VM creation allocates `struct kvm_arch` and its stage-2 MMU, optional nested MMUs, VGIC/timer/PMU state, SMCCC filters, ID registers, and pKVM handles. vCPU execution reads and writes `struct kvm_cpu_context` plus `vcpu_sysreg` slots. Fine-grained UNDEF and VNCR-capable sysregs are encoded into enums and masks so sysreg save/restore and nested EL2 emulation can index them uniformly.

## Dependencies
Depends on broad KVM and arm64 infrastructure: GICv3, timers, PMU, SMCCC, PSCI, CPU feature detection, VNCR mapping, per-CPU support, atomics, maple trees, and many sysreg definitions. This is one of the most connected headers in the arm64 KVM stack.

## Integration Points
Everything in arm64 KVM integrates through this file: VM creation/destruction, vCPU load/run/put paths, stage-2 MMU management, protected KVM, nested virtualization, sysreg emulation, PMU/SMCCC filtering, and debugfs helpers. Its struct layouts are also consumed by assembly save/restore paths and EL2 code.

## Risks
Layout drift here has huge blast radius. Changing enum ordering, sysreg offsets, or context structure layout can break assembly save/restore code and VNCR handling. Concurrency-sensitive fields such as VMIDs, refcounts, memcaches, and nested MMU pointers also have subtle locking expectations that are only partially visible in the declarations.

## Test/Build Signals
Strong signals are successful allmodconfig-style KVM builds, vCPU/VM lifecycle selftests, nested virtualization tests, pKVM enablement tests, and lack of save/restore corruption in sysreg-heavy or SVE/PMU-enabled guests.
