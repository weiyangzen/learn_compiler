# Research: sources/linux/include/linux/kvm_host.h

## Purpose
`kvm_host.h` is the central in-kernel host-side KVM interface. It defines the architecture-neutral VM, vCPU, memory-slot, IRQ-routing, I/O-bus, guest-memory, and helper contracts that KVM core code and architecture backends share. The file is intentionally broad: it binds common KVM object lifetime, address translation, dirty logging, vCPU requests, guest access, event delivery, and module initialization into one public internal header.

## Important APIs/Data Structures
The primary objects are `struct kvm`, `struct kvm_vcpu`, `struct kvm_memory_slot`, `struct kvm_memslots`, `struct kvm_io_bus`, `struct kvm_kernel_irq_routing_entry`, `struct kvm_irq_routing_table`, `struct gfn_to_hva_cache`, `struct gfn_to_pfn_cache`, and `struct kvm_host_map`. Address types come from `kvm_types.h`: `gva_t`, `gpa_t`, `gfn_t`, `hva_t`, `hpa_t`, and `kvm_pfn_t`.

Important helper families include vCPU requests (`kvm_make_all_cpus_request`, `kvm_make_vcpus_request_mask`, `KVM_ARCH_REQ*`), memory-slot lookup and iteration (`kvm_memslots`, `gfn_to_memslot`, `kvm_for_each_memslot_in_gfn_range`), guest memory access (`kvm_read_guest*`, `kvm_write_guest*`, `kvm_get_guest`, `kvm_put_guest`), PFN/HVA translation (`gfn_to_hva*`, `kvm_faultin_pfn`, `is_error_pfn`), dirty marking (`mark_page_dirty*`), vCPU blocking/kicking (`kvm_vcpu_block`, `kvm_vcpu_halt`, `kvm_vcpu_wake_up`, `__kvm_vcpu_kick`), and host mapping (`kvm_vcpu_map`, `kvm_vcpu_unmap`, `kvm_vcpu_map_readonly`).

## Control Flow
Most logic is declarative or inline. Runtime flow starts with `kvm_init()` and ends through `kvm_exit()`. Userspace-created VMs are represented by `struct kvm`, vCPUs by `struct kvm_vcpu`, and guest memory by generation-tracked `struct kvm_memslots`. Guest access helpers translate GPA/GFN values through memslots to HVA/PFN values, then copy, map, fault in, or mark pages dirty. vCPU request helpers set request bits and optionally wait for target vCPUs to leave guest mode. I/O bus helpers route emulated PIO/MMIO ranges to `struct kvm_io_device` implementations. IRQ-routing structures provide GSI-to-delivery metadata for irqfd, MSI, s390, Hyper-V, and Xen-style routes.

## Dependencies
This header depends on Linux locking (`mutex`, `spinlock`, `rwlock`, `rcuwait`), memory management (`mm`, `mmu_notifier`, page and PFN APIs), RCU, xarrays, interval trees, irq bypass, MSI, notifiers, ftrace, and architecture headers through `<asm/kvm_host.h>` and `<asm/signal.h>`. It includes `linux/kvm.h`, `linux/kvm_para.h`, `linux/kvm_types.h`, and `linux/kvm_dirty_ring.h`.

## Integration Points
Architecture KVM code supplies arch-specific portions of `struct kvm`/`struct kvm_vcpu`, implements callbacks such as memory-region preparation and shadow-MMU flushing, and may override address-space and private-memory capabilities. Core KVM uses this header across `virt/kvm/` and arch `kvm/` directories. Userspace ABI definitions live in UAPI headers, while this file describes internal kernel contracts that implement those ioctls.

## Risks
The file coordinates many concurrency domains: SRCU-protected memslot readers, RCU I/O buses, vCPU mutexes, mmu notifier invalidations, dirty-ring state, and request bits. Generation-number misuse can create stale memslot cache hits. PFN error encodings share high address bits and must not collide with valid host PFNs. Inline helpers hide locking assumptions, so callers must observe slot lifetime, page-release, and dirty-tracking rules.

## Test/Build Signals
Build signals are KVM-enabled kernel configurations and architecture backends that include this file. Compile failures often indicate missing arch definitions, feature macros, or structure members. Runtime coverage comes from KVM selftests, guest boot tests, memory-slot update tests, dirty-log tests, irqfd/ioeventfd tests, and architecture-specific MMU tests.
