# Research: sources/linux/tools/include/uapi/linux/kvm.h

## Purpose

`kvm.h` defines the primary userspace ABI for Kernel-based Virtual Machine control. It covers VM and vCPU creation, memory slots, run-state exits, interrupt routing, device control, capabilities, register access, dirty logging, clocks, and a large ioctl namespace.

## Important APIs and Data Structures

Core structures include `kvm_userspace_memory_region`, `kvm_userspace_memory_region2`, `kvm_run`, `kvm_irq_level`, `kvm_irqchip`, `kvm_coalesced_mmio*`, `kvm_translation`, `kvm_dirty_log`, `kvm_clear_dirty_log`, `kvm_signal_mask`, `kvm_mp_state`, `kvm_guest_debug`, `kvm_ioeventfd`, `kvm_enable_cap`, `kvm_irq_routing`, `kvm_irqfd`, `kvm_clock_data`, `kvm_reg_list`, `kvm_one_reg`, `kvm_msi`, `kvm_create_device`, and `kvm_device_attr`. Constants include `KVM_API_VERSION`, `KVM_EXIT_*`, `KVM_CAP_*`, memory flags, register ID encodings, and many `KVM_*` ioctls.

## Control Flow

Userspace opens `/dev/kvm`, checks API and capabilities, creates a VM, maps guest memory, creates vCPUs, mmaps each `kvm_run`, then loops on `KVM_RUN`. Each exit reason selects a union arm inside `kvm_run`; userspace emulates or services it and re-enters.

## Dependencies

The header includes `<linux/const.h>`, `<linux/types.h>`, `<linux/compiler.h>`, `<linux/ioctl.h>`, `<asm/kvm.h>`, and `<linux/kvm_types.h>`. Many architecture-specific payloads are supplied externally.

## Integration Points

It is the contract for VMMs, architecture KVM headers, irqfd/ioeventfd, VFIO device attachment, dirty logging, guest memory fd support, and register/device control APIs.

## Risks

The ABI is capability-gated and architecture-dependent. `kvm_run` union interpretation must match `exit_reason`. Flexible arrays, user pointers, and memory-slot flags require strict size and alignment handling.

## Test and Build Signals

Signals include VMM compile tests, API version checks, capability probing, minimal VM boot/run loops, exit reason coverage, memory slot and dirty-log tests, interrupt routing tests, and architecture register access tests.
