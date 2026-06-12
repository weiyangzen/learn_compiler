# Research: sources/linux/arch/s390/kvm/pci.c

## Purpose
This file implements s390 KVM support for interpreted zPCI passthrough and adapter event notification forwarding. It binds host zPCI devices to a KVM guest, manages adapter interruption forwarding tables, and translates KVM zPCI ioctls into host-side CLP/airq operations.

## Important APIs/Data Structures
The global `struct zpci_aift *aift` owns the guest-adapter interruption table (`gait`), summary-bit vector (`sbv`), and `kvm_zdev` lookup array. Core entry points are `kvm_s390_pci_aen_init/exit()`, `kvm_s390_pci_zpci_op()`, `kvm_s390_pci_init_list()`, `kvm_s390_pci_clear_list()`, `kvm_s390_pci_init()`, and `kvm_s390_pci_exit()`. Internal helpers manage forwarding setup and teardown: `kvm_s390_pci_aif_enable()`, `kvm_s390_pci_aif_disable()`, `kvm_zpci_set_airq()`, `kvm_zpci_clear_airq()`, and KVM registration callbacks.

## Control Flow
Module init installs zPCI registration hooks and optionally allocates the shared AIFT state. When a device is associated with a VM, `kvm_s390_pci_register_kvm()` allocates `kvm_zdev`, optionally enables interpretation, stores the guest GISA address in the host device, and links the device into the VM list. A guest `KVM_S390_ZPCIOP_REG_AEN` request flows through `kvm_s390_pci_zpci_op()` into `kvm_s390_pci_aif_enable()`, which pins guest AIBV/AISB pages, accounts locked memory, allocates summary bits, writes GAIT entries, rewrites the guest FIB for interpreted delivery, and issues host modify-PCI commands. Deregistration unwinds those steps and releases accounting and pinned pages.

## Dependencies
The implementation depends on Linux KVM locking and memslot translation, s390 zPCI host interfaces (`zpci_mod_fc`, `zpci_set_irq_ctrl`, device enable/disable helpers), airq vector management, SCLP capability bits, and GISA/GISC helpers from s390 KVM core. It also relies on current-task memlock accounting and long-term pinning APIs.

## Integration Points
This is the main glue between KVM s390 and host zPCI/VFIO infrastructure. `pci.h` defines the shared state it manipulates. `kvm-s390.h` contributes GISA/GISC helpers and VCPU interpretation setup. Userspace reaches this code via `KVM_S390_ZPCIOP_*` operations, while device open/close paths reach it through the registered `zpci_kvm_hook`.

## Risks
The main risk surface is resource lifetime: pinned guest pages, memlock accounting, summary-bit allocation, and device/GISA state must unwind cleanly on partial failures. Lock ordering between `zdev->kzdev_lock`, `kvm->lock`, `aift->aift_lock`, and `aift->gait_lock` is delicate. Another risk is stale host forwarding if device disable/deregister commands fail and `force` cleanup has to proceed anyway.

## Test/Build Signals
There are no direct selftests in this file. Build coverage comes from s390 KVM plus zPCI configs. Runtime confidence comes from VFIO/zPCI passthrough workflows, interpreted interrupt delivery, and error-path logging when CLP or pinning operations fail.
