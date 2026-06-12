# Research: sources/linux/virt/kvm/dirty_ring.c

## Purpose
Common KVM dirty-ring tracking implementation for reporting guest memory dirties to userspace through per-vCPU rings.

## Important APIs/data structures
Provides dirty-ring sizing/reserved-entry helpers, bitmap fallback decisions, push/check/free/reset logic, and dirty GFN state transitions.

Observed top-level signals: `int __weak kvm_cpu_dirty_log_size(struct kvm *kvm)`, `u32 kvm_dirty_ring_get_rsvd_entries(struct kvm *kvm)`, `bool kvm_use_dirty_bitmap(struct kvm *kvm)`, `bool kvm_arch_allow_write_without_running_vcpu(struct kvm *kvm)`, `static u32 kvm_dirty_ring_used(struct kvm_dirty_ring *ring)`, `static bool kvm_dirty_ring_soft_full(struct kvm_dirty_ring *ring)`, `static bool kvm_dirty_ring_full(struct kvm_dirty_ring *ring)`, `static void kvm_reset_dirty_gfn(struct kvm *kvm, u32 slot, u64 offset, u64 mask)`.

## Control flow
When guest memory is dirtied, KVM pushes slot/offset entries into the ring; fullness checks request userspace collection; reset paths validate harvested entries and mark pages dirty as needed.

## Dependencies
Uses `linux/kvm_host.h`, KVM UAPI, vmalloc, `linux/kvm_dirty_ring.h`, KVM tracepoints, and `kvm_mm.h`.

## Integration points
Selected by KVM dirty-ring config symbols and used by architecture memory-management paths and KVM_RUN ABI handling.

## Risks
Memory ordering with userspace, reserved entry accounting, and fallback bitmap behavior are high-risk ABI/correctness areas.

## Test/build signals
Run KVM dirty log/dirty ring selftests, including full-ring and reset flows, on architectures selecting dirty ring support.
