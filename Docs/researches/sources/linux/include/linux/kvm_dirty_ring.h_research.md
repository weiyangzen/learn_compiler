# Research: sources/linux/include/linux/kvm_dirty_ring.h

## Purpose
This header declares the KVM dirty-ring interface used to record guest memory dirtying in a ring buffer instead of or alongside bitmap-based dirty logging.

## Important APIs/Data Structures
`struct kvm_dirty_ring` stores `dirty_index`, `reset_index`, total ring `size`, and the userspace-visible `struct kvm_dirty_gfn *dirty_gfns` array. APIs include `kvm_cpu_dirty_log_size()`, `kvm_use_dirty_bitmap()`, `kvm_arch_allow_write_without_running_vcpu()`, reserved-entry query, allocation, reset, push, request checking, page lookup, and free.

## Control Flow
When dirty rings are enabled, KVM allocates a ring per vCPU or context, pushes slot/offset entries as guest pages are dirtied, and userspace resets consumed entries. Reserved entries prevent overflow. If the feature is unavailable, inline stubs indicate bitmap logging and make ring operations no-op or unsupported.

## Dependencies
It depends on KVM host types, dirty GFN UAPI structures, page references, and `CONFIG_HAVE_KVM_DIRTY_RING`.

## Integration Points
The header integrates KVM memory-slot dirty tracking, vCPU run loops, userspace mmap/page access for dirty rings, architecture-specific write allowances, and legacy dirty bitmap fallback.

## Risks
Ring index synchronization with userspace is critical. Overflow or insufficient reserved entries can lose dirty events. Architecture-specific writes without a running vCPU must be explicitly allowed. Disabled stubs can hide feature absence unless callers check policy.

## Test/Build Signals
Tests should cover ring allocation/free, dirty push ordering, reset semantics, reserved-entry limits, mmap/page lookup, request signaling, bitmap fallback, and architecture-specific dirty logging behavior.
