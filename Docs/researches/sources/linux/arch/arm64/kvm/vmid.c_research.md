# Research: sources/linux/arch/arm64/kvm/vmid.c

## Purpose
This file implements the ARM64 KVM VMID allocator. It tracks VMID generations, reserves active per-CPU VMIDs across rollover, and issues global guest-context invalidation when the allocator wraps.

## Important APIs/Data Structures
Key state is `vmid_generation`, `vmid_map`, per-CPU `active_vmids`, and per-CPU `reserved_vmids`. Public entry points are `kvm_arm_vmid_clear_active()`, `kvm_arm_vmid_update()`, `kvm_arm_vmid_alloc_init()`, and `kvm_arm_vmid_alloc_free()`. Internal helpers `flush_context()`, `check_update_reserved_vmid()`, and `new_vmid()` implement rollover and reuse.

## Control Flow
Initialization reads the hardware VMID width, seeds generation state, and allocates the bitmap. A vCPU schedule-in/update path calls `kvm_arm_vmid_update()`, which tries a fast per-CPU compare/exchange and falls back to `cpu_vmid_lock` when generation checks fail. On exhaustion, `new_vmid()` increments the generation and `flush_context()` rebuilds the reserved set and calls into hypervisor context flush.

## Dependencies
The file uses Linux bitmap/atomic/spinlock primitives and depends on `asm/kvm_asm.h` and `asm/kvm_mmu.h` for VMID width and hypervisor flush support. Its algorithm is explicitly modeled after the ASID allocator in [`sources/linux/arch/arm64/mm/context.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/context.c).

## Integration Points
This allocator is consumed by KVM VM/vCPU context-switch paths rather than by generic MM code. Its global flush path integrates with `__kvm_flush_vm_context`, and its generation rules must remain compatible with whatever stores `struct kvm_vmid->id`.

## Risks
The critical risks are rollover races, leaking reserved VMIDs, and allocating VMID 0 despite the explicit reservation rule. The file chooses eager broadcast invalidation instead of deferred per-CPU flush tracking, so any mistake here has system-wide guest TLB consequences.

## Test/Build Signals
Build signals are clean compilation against KVM MMU headers and no missing hypervisor symbols. Runtime signals are stable guest context switches under VMID pressure, correct behavior after rollover, and absence of guest memory corruption or stale translation use after `kvm_call_hyp(__kvm_flush_vm_context)`.
