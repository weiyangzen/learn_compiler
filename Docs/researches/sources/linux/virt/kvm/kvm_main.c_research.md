# Research: sources/linux/virt/kvm/kvm_main.c

## Purpose

`kvm_main.c` is the common KVM core. It implements VM and vCPU file lifetimes, common ioctls, memslot management, MMU notifier handling, guest memory access helpers, dirty logging, device framework plumbing, I/O bus dispatch, debug/stat interfaces, hardware virtualization enable/disable coordination, and KVM module initialization/exit.

## Important APIs/Data Structures

- Global state:
  - `kvm_lock`, `vm_list`
  - `kvm_vcpu_cache`
  - per-CPU `kvm_running_vcpu` and `cpu_kick_mask`
  - debugfs root `kvm_debugfs_dir`
- VM/vCPU lifecycle:
  - `kvm_create_vm()`, `kvm_destroy_vm()`
  - `kvm_get_kvm()`, `kvm_get_kvm_safe()`, `kvm_put_kvm()`
  - `kvm_vm_ioctl_create_vcpu()`, `kvm_destroy_vcpus()`
  - `vcpu_load()`, `vcpu_put()`
- Memory and MMU:
  - `kvm_set_memory_region()`, `kvm_set_memslot()`, `kvm_swap_active_memslots()`
  - `kvm_mmu_invalidate_begin()`, `kvm_mmu_invalidate_range_add()`, `kvm_mmu_invalidate_end()`
  - `hva_to_pfn()`, `__kvm_faultin_pfn()`, `__gfn_to_page()`
  - guest read/write/cache helpers
- Userspace interfaces:
  - `/dev/kvm` file ops, VM file ops, vCPU file ops, device file ops
  - `KVM_CREATE_VM`, `KVM_CREATE_VCPU`, `KVM_RUN`, memory-region, dirty-log, irqfd/ioeventfd, MSI, device, stats, guest_memfd, and memory-attribute ioctls.
- Device and I/O bus:
  - `kvm_register_device_ops()`, `kvm_unregister_device_ops()`
  - `kvm_io_bus_register_dev()`, `kvm_io_bus_unregister_dev()`, `kvm_io_bus_read()`, `kvm_io_bus_write()`

## Control Flow

Module initialization creates the vCPU slab, allocates per-CPU kick masks, initializes irqfd and async page fault support, sets file-operation owners, initializes debugfs, registers VFIO and guest_memfd helpers, optionally enables hardware virtualization, and finally registers `/dev/kvm`. Exit deregisters the misc device, tears down virtualization/debugfs/caches, and exits guest_memfd, VFIO, async PF, and irqfd support.

Creating a VM allocates an architecture VM, initializes locks, SRCU domains, eventfd state, PFN-cache lists, memslot arrays, I/O buses, IRQ routing, architecture state, hardware virtualization, MMU notifiers, coalesced MMIO, and debugfs. It then publishes the VM in `vm_list`, increments preempt notifier usage, and registers PM notification. Destruction reverses those steps after the last reference drops.

Creating a vCPU reserves a slot under `kvm->lock`, allocates the vCPU object and shared `struct kvm_run` page, calls architecture creation, optionally allocates dirty-ring state, publishes the vCPU in `vcpu_array`, creates the vCPU fd, increments `online_vcpus`, then runs post-create/debugfs hooks. `KVM_RUN` verifies process ownership and VM liveness, updates the running pid if needed, marks `wants_to_run`, delegates execution to architecture code, and records userspace-exit tracing.

Memslot updates validate userspace memory-region input, allocate a new persistent slot, optionally bind guest_memfd, prepare arch metadata and dirty bitmap state, install changes through inactive/active memslot swapping, synchronize SRCU readers, and commit architecture-visible state. Deletes and moves first install an invalid shadow slot and flush shadow mappings before final replacement.

MMU notifier callbacks translate HVA ranges into GFN ranges, lock the MMU, call architecture handlers, track invalidate ranges and counts, invalidate PFN caches, flush remote TLBs when needed, and wake memslot updaters waiting for notifier completion.

## Dependencies

- Architecture KVM hooks provide VM/vCPU allocation, vCPU run, MMU operations, memslot hooks, interrupt support, device-specific behavior, virtualization enable/disable, and many ioctl handlers.
- Linux core subsystems used include mmu notifiers, SRCU/RCU, anon inodes, misc devices, debugfs, syscore, CPU hotplug, preempt notifiers, folios/GUP, workqueues via irqfd, and user-copy helpers.
- Local KVM files integrated here include `eventfd.c`, `irqchip.c`, `guest_memfd.c`, `pfncache.c`, `vfio.c`, `coalesced_mmio.c`, `async_pf.c`, `dirty_ring.c`, and stats code.

## Integration Points

- `/dev/kvm` is the root userspace ABI; VM fds, vCPU fds, device fds, stats fds, and guest_memfd fds all originate from flows in this file.
- Memory slots are the central contract between userspace memory, architecture MMUs, dirty logging, guest_memfd private memory, and HVA/GFN helpers.
- Eventfd support enters through VM ioctls and registers devices on I/O buses or irqfd lists initialized here.
- VFIO is registered as a KVM device type during common init.
- Debugfs and binary stats expose VM/vCPU counters globally and per VM/vCPU.
- Perf guest callbacks use `kvm_running_vcpu` to attribute PMU events to guest state.

## Risks

- Lock ordering is explicit and broad: `kvm->lock` before `slots_lock` before `irq_lock`, with `slots_arch_lock`, SRCU, MMU lock, and notifier locks adding more constraints.
- Memslot generation and active/inactive swapping must stay coherent or vCPUs can observe freed slots or stale arch metadata.
- MMU notifier begin/end accounting must remain balanced, including teardown paths where notifiers are unregistered mid-invalidation.
- HVA-to-PFN resolution must distinguish refcounted pages, pinned pages, PFNMAP/IO mappings, writable mappings, and unsafe unpinned access.
- Dirty bitmap and dirty-ring modes are mutually constrained; enabling capabilities after vCPU or memslot creation is intentionally limited.
- Device and vCPU fd creation transfer KVM references; failure paths use `kvm_put_kvm_no_destroy()` to avoid destroying an in-use VM.
- The source snapshot contains a few apparent syntax/duplication issues, such as an extra brace in `kvm_mmu_free_memory_cache()`/debugfs region formatting, so full compile validation is important before treating this copy as build-clean.

## Test/Build Signals

- Build signals include successful compilation across architecture configs, `CONFIG_KVM_COMPAT`, dirty-ring variants, guest_memfd, VFIO, irqchip, MMIO, and generic hardware-enabling options.
- Runtime smoke tests should cover `/dev/kvm` open, API version, VM creation/destruction, vCPU creation, `KVM_RUN`, memory slot create/delete/move/flags, dirty log get/clear/reset, irqfd/ioeventfd, create-device, stats fds, and guest_memfd creation.
- MMU notifier and memslot tests should stress concurrent invalidation, userspace memory unmap, slot deletion, and GFN/HVA cache refresh.
- Debug signals include tracepoints for TLB flushes, IRQs, halt polling, memory attributes, and userspace exits, plus debugfs/stat fds.
