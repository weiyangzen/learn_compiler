# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/kvm_util_arch.h

## Purpose
This arm64 architecture-specific KVM selftest header defines per-architecture extension fields for generic `kvm_util` VM/MMU structures.

## Important APIs/Data Structures
- `struct kvm_mmu_arch` is currently empty for arm64.
- `struct kvm_vm_arch` stores whether a VM has a GIC and the associated GIC device fd.

## Control Flow
The header has no control flow; it provides structure definitions used by generic selftest code.

## Dependencies
It relies on `bool` being available from the including context or common selftest headers.

## Integration Points
Generic KVM utility code can embed `struct kvm_vm_arch` inside `struct kvm_vm` and use `has_gic`/`gic_fd` to track arm64 VGIC setup state. The empty MMU arch structure reserves a type slot for generic code that expects per-architecture MMU state.

## Risks
Because `struct kvm_mmu_arch` is empty, any future arm64 MMU-specific state requires ABI-aware updates to utility code. `gic_fd` lifecycle must be kept consistent with VM cleanup in helpers that create or destroy VGIC devices.

## Test/Build Signals
There is no standalone test. Build success of arm64 selftests using generic KVM utilities confirms the structure contract is sufficient for the current code.
