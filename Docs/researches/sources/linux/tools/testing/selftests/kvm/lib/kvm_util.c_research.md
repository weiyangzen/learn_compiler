# Research: sources/linux/tools/testing/selftests/kvm/lib/kvm_util.c

## Purpose
This is the core KVM selftest utility implementation. It opens KVM, creates and tears down VMs/vCPUs, manages memory slots and guest address mappings, loads the test ELF into the guest, handles irqchip/device/ioctl helpers, supports dirty rings, manages guest random state, and exposes binary stats access.

## Important APIs/data structures
Important globals are `guest_random_seed`, `guest_rng`, and `last_guest_seed`. Major APIs include KVM opening/capability helpers, `____vm_create()`, `__vm_create()`, `__vm_create_with_vcpus()`, `kvm_vm_restart()`, `kvm_vm_release()`, `kvm_vm_free()`, `vm_mem_add()`, `vm_userspace_mem_region_add()`, `memslot2region()`, memory-region mutation helpers, `__vm_vcpu_add()`, `vm_unused_gva_gap()`, `__vm_alloc()`, `virt_map()`, `addr_gpa2hva()`, `addr_hva2gpa()`, `addr_gpa2alias()`, `vm_create_irqchip()`, `vcpu_run()`, KVM device attribute helpers, IRQ routing helpers, `vm_dump()`, `exit_reason_str()`, physical page allocation, stats readers, and weak arch hooks.

## Control flow
Construction starts by computing mode traits and page-table levels in `____vm_create()`, opening `/dev/kvm`, initializing valid virtual/physical ranges, and allocating sparsebit state. `__vm_create()` sizes slot0, adds anonymous or guest_memfd-backed memory, loads the current executable ELF, initializes ucall, seeds guest RNG, and invokes `kvm_arch_vm_post_create()`. `__vm_create_with_vcpus()` adds vCPUs and finalizes arch state. Memory-region creation validates alignment, GPA range, overlap, and slot uniqueness; mmaps backing memory; optionally handles THP/HugeTLB/shared memory/guest_memfd; registers `KVM_SET_USER_MEMORY_REGION2`; and inserts region indexes. vCPU creation calls `KVM_CREATE_VCPU`, maps `struct kvm_run`, opens stats FDs, and links the vCPU into the VM.

## Dependencies
The file depends on the KVM UAPI, Linux list/hash/rbtree/sparsebit helpers, `test_util.h`, `processor.h`, `ucall_common.h`, libc mmap/resource/signal APIs, and architecture weak overrides for page tables, vCPU setup, protected-memory behavior, default irqchip behavior, and VM lifecycle.

## Integration points
Nearly every KVM selftest uses this file through `kvm_util.h`. Architecture-specific `processor.c` files override weak hooks and provide page-table/vCPU functions. `elf.c`, `io.c`, and ucall arch files are called during VM creation. GIC/VGIC code uses the device helpers, and memory stress/page-table tests use memslot and dirty-log helpers.

## Risks
This file is high blast-radius infrastructure. Memory-slot creation has many alignment and backing-source assumptions, and comments note `vm_mem_add()` needs refactoring. VM restart must faithfully restore irqchip and all memslots. `KVM_SET_USER_MEMORY_REGION2` is now required. Signal handlers turn unexpected host faults into test failures, which can mask normal debugger behavior.

## Test/build signals
Build requires current KVM headers with `KVM_SET_USER_MEMORY_REGION2` and optional binary stats support. Runtime signals include early skip when `/dev/kvm` is inaccessible, capability assertion failures, detailed VM dumps on allocation failures, and KVM exit reason strings in test diagnostics.
