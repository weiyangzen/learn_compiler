# Research: sources/linux/arch/riscv/kvm/vmid.c

## Purpose
Manages guest-stage VMID allocation and rollover for RISC-V KVM, including global TLB invalidation when hardware VMIDs wrap.

## Important APIs/data structures
- Global allocator state: `vmid_version`, `vmid_next`, `vmid_bits`, and `vmid_lock`.
- `kvm_riscv_gstage_vmid_detect()`, `..._bits()`, `..._init()`, `..._ver_changed()`, `..._update()`.
- `struct kvm_vmid` embedded in `kvm->arch`.

## Control flow
- Boot-time detection writes `HGATP` to discover the number of hardware VMID bits and disables VMID use if there are too few entries for the CPU count.
- Each VM starts with invalid version/VMID.
- On vCPU entry, `kvm_riscv_gstage_vmid_update()` checks whether the VM’s stored version is stale; if so it allocates a new VMID under a spinlock.
- When `vmid_next` wraps, the allocator increments `vmid_version`, flushes guest TLBs on all CPUs, restarts allocation from VMID 1, and forces all VCPUs to refresh `HGATP`.

## Dependencies
- CSR `HGATP` encoding helpers, local/remote HFENCE helpers, and KVM request dispatch.
- CPU topology via `num_possible_cpus()` and `cpu_online_mask`.

## Integration points
- VM init in [`vm.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/riscv/kvm/vm.c) initializes per-VM VMID state.
- vCPU entry paths must call `kvm_riscv_gstage_vmid_update()` before using guest-stage translations.

## Risks
- Global rollover is expensive because it forces all running guests through TLB invalidation and VM exits.
- VMID disablement on low-bit hardware removes tagging benefits entirely.
- Correctness depends on version comparison and `KVM_REQ_UPDATE_HGATP` propagation to every vCPU.

## Test/build signals
- Boot-time logs/behavior should reflect detected VMID bit count.
- Runtime signal is stable guest execution across VMID wrap events without stale guest-stage TLB mappings.
