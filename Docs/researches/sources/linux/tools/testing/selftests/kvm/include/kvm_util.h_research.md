# Research: sources/linux/tools/testing/selftests/kvm/include/kvm_util.h

## Purpose
Defines the central KVM selftest utility API for VM/vCPU lifecycle, memory slots, guest virtual memory, ioctl wrappers, register access, stats, IRQ routing, dirty logging, CPU pinning, and architecture hooks.

## Important APIs/data structures
`struct kvm_vm`, `struct kvm_vcpu`, `struct userspace_mem_region`, `struct kvm_mmu`, `struct vm_shape`, `enum vm_guest_mode`, `enum kvm_mem_region_type`, ioctl macros `kvm_ioctl`, `vm_ioctl`, `vcpu_ioctl`, creation helpers `vm_create*`, memory helpers `vm_mem_add()`, `virt_map()`, address translators, vCPU register helpers, stats helpers, and IRQFD/routing helpers.

## Control flow
Tests create a VM shape, add memory and vCPUs, configure arch state, run vCPUs with `KVM_RUN`, handle exits, and tear down. The wrapper macros assert ioctl success and detect dead VMs via `KVM_CHECK_EXTENSION`.

## Dependencies
Includes Linux KVM UAPI, kernel list/rbtree/hashtable helpers, `test_util.h`, `kvm_syscalls.h`, `kvm_util_arch.h`, `kvm_util_types.h`, and `sparsebit.h`.

## Integration points
Architecture headers supply `struct kvm_mmu_arch`, `struct kvm_vm_arch`, vCPU setup, page-table, and dump hooks. Most KVM selftests include this header directly or indirectly.

## Risks
It is a broad ABI layer; changes can affect almost every test. Memory-region trees and sparsebit page accounting must remain consistent with KVM memslots and guest page sizes.

## Test/build signals
Successful selftest builds validate arch hook availability. Runtime assertions provide ioctl names, errno, and VM-killed diagnostics.
