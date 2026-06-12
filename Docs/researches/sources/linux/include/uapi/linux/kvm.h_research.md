# Research: sources/linux/include/uapi/linux/kvm.h

## Purpose
This header is the main userspace ABI for `/dev/kvm`, VM file descriptors, vCPU file descriptors, and device file descriptors. It defines KVM API version 12, memory-slot descriptors, vCPU run shared memory, exit reason payloads, capability numbers, ioctl numbers, dirty logging structures, IRQ routing, device control, statistics descriptors, and newer private-memory/guest-memfd interfaces.

## Important APIs/data structures
- `struct kvm_userspace_memory_region` and `struct kvm_userspace_memory_region2` describe guest physical memory slots; flags include dirty logging, read-only memory, and guest-memfd-backed private memory.
- `struct kvm_run` is the mmaped vCPU run page. It contains input flags such as `request_interrupt_window` and `immediate_exit`, output `exit_reason`, and a large union keyed by `KVM_EXIT_*`.
- Exit ABI constants cover classic exits (`KVM_EXIT_IO`, `KVM_EXIT_MMIO`, `KVM_EXIT_HLT`) and architecture/security-specific exits such as Hyper-V, Xen, RISC-V SBI/CSR, TDX, SNP certificate requests, ARM SEA/LDST64B, and memory faults.
- Ioctls are split by fd lifetime: system `/dev/kvm` ioctls (`KVM_GET_API_VERSION`, `KVM_CREATE_VM`, `KVM_CHECK_EXTENSION`), VM ioctls (`KVM_CREATE_VCPU`, memory slots, IRQ chip/routing, clocks, devices, guest memfd), vCPU ioctls (`KVM_RUN`, register state, interrupts, debug, one-reg), and device ioctls (`KVM_SET_DEVICE_ATTR`, `KVM_GET_DEVICE_ATTR`).
- `KVM_CAP_*` numbers are the feature discovery namespace used with `KVM_CHECK_EXTENSION` and sometimes `KVM_ENABLE_CAP`.
- `struct kvm_irq_routing`, `struct kvm_irqfd`, `struct kvm_ioeventfd`, `struct kvm_dirty_log`, `struct kvm_clear_dirty_log`, `struct kvm_dirty_gfn`, `struct kvm_stats_header`, and `struct kvm_stats_desc` define major device-model, migration, and observability ABIs.

## Control flow
Userspace first opens `/dev/kvm`, verifies `KVM_GET_API_VERSION`, probes capabilities, and creates a VM. It then configures memory slots, optional IRQ chips/devices/routing, creates vCPUs, mmaps each `struct kvm_run`, initializes architecture registers, and repeatedly issues `KVM_RUN`. On return, `exit_reason` selects the union member that userspace must emulate or respond to before re-entering. Dirty logging can be bitmap-based, clear-log based, or dirty-ring based depending on negotiated capabilities. Private-memory guests add guest-memfd creation and memory-attribute management before run-time faults can be resolved.

## Dependencies
The header depends on generic UAPI helpers (`linux/const.h`, `linux/types.h`, `linux/compiler.h`, `linux/stddef.h`, `linux/ioctl.h`) and includes `asm/kvm.h` for architecture-specific register structures, exit payloads, and feature macros. Kernel-only builds may also include `linux/kvm_types.h`.

## Integration points
This is consumed by virtual machine monitors, emulators, test harnesses, and language bindings that speak the KVM ioctl ABI. It integrates with architecture UAPI headers, VFIO/iommufd-style device assignment through KVM device control, eventfd-driven interrupt and MMIO notification, migration tooling through dirty logs and binary stats, and confidential-computing flows through guest_memfd, memory attributes, TDX/SNP-related exits, and encryption ioctls.

## Risks
`struct kvm_run` is shared and mutable by userspace, so kernel-side access has TOCTOU hazards called out by `HINT_UNSAFE_IN_KVM`. ABI fields, ioctl numbers, capability numbers, and struct packing cannot be renumbered or resized incompatibly. Many ioctls are architecture- or capability-gated, so portable userspace must probe first. Flexible arrays and userspace pointers require correct 32/64-bit ABI handling. New fields in emulation failures, stats, dirty rings, or guest memory must preserve reserved/padding behavior.

## Test/build signals
Build signals include successful UAPI header export, architecture builds that provide matching `asm/kvm.h` definitions, and compile tests for common VMMs. Runtime signals include KVM selftests for API version, capability probing, memory-slot setup, `KVM_RUN` exits, dirty log/ring behavior, irqfd/ioeventfd routing, one-reg access, stats fd reads, and guest_memfd/private-memory workflows.
