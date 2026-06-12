# Research: sources/linux/arch/s390/kvm/pv.c

## Purpose
This file implements s390 Protected Virtualization host support. It manages Ultravisor-backed secure VM and secure VCPU lifecycle, page conversion/import/export, secure image unpacking, deferred teardown, mmu-notifier cleanup, and dump operations for protected guests.

## Important APIs/Data Structures
Public entry points include `kvm_s390_pv_init_vm()`, `kvm_s390_pv_deinit_vm()`, `kvm_s390_pv_deinit_cleanup_all()`, `kvm_s390_pv_set_aside()`, `kvm_s390_pv_deinit_aside_vm()`, `kvm_s390_pv_create_cpu()`, `kvm_s390_pv_destroy_cpu()`, `kvm_s390_pv_make_secure()`, `kvm_s390_pv_convert_to_secure()`, `kvm_s390_pv_destroy_page()`, `kvm_s390_pv_unpack()`, `kvm_s390_pv_set_sec_parms()`, `kvm_s390_pv_dump_cpu()`, `kvm_s390_pv_dump_stor_state()`, and `kvm_s390_pv_dump_complete()`. Key internal structures are `pv_make_secure` and `pv_vm_to_be_destroyed`, which hold per-operation state and deferred-destroy metadata.

## Control Flow
VM creation allocates base and variable UV storage, registers an MMU notifier once, prepares a UVCB, disables huge-page usage for the guest gmap, and issues `UVC_CMD_CREATE_SEC_CONF`. VCPU creation allocates per-CPU secure storage plus a SIDA page, then issues `UVC_CMD_CREATE_SEC_CPU`. Page conversion and unpacking run under KVM SRCU and `import_lock`, fault guest pages in, optionally export shared ownership first, and call UV conversion/import commands. Teardown supports normal destroy, fast destroy, and deferred “set aside” cleanup; the code tracks leftover secure VMs and frees resources only after successful UV destroy operations.

## Dependencies
The file depends on the s390 Ultravisor ABI in `<asm/uv.h>`, page-fault-in helpers, folio/pagewalk APIs, MMU notifier infrastructure, KVM MM state, and GMAP destruction helpers. It also uses atomic protected-VM reference counting in `mm->context.protected_count` to coordinate page export behavior and deferred cleanup.

## Integration Points
`kvm-s390.h` declares most of these APIs and inline handle accessors. Core KVM VM/VCPU lifecycle code calls into this file for PV enablement, CPU transitions, and cleanup. Guest-memory conversion ties into fault-in and MMU-notifier paths, and dump completion unblocks all VCPUs through core KVM helpers.

## Risks
The biggest risks are around irreversible state transitions and cleanup ordering. Failed UV destroys intentionally leak memory because the memory may no longer be safely reclaimable, so incorrect error handling would be severe. There is also subtle concurrency between userspace teardown, MM teardown, notifier release, and leftover protected VM cleanup. Shared-page import/export semantics are another high-risk area because ownership rules change depending on UV features and protected VM count.

## Test/Build Signals
Build coverage depends on UV/PV-enabled s390 KVM configs. Runtime validation comes from protected guest bring-up, secure image unpack flows, secure VCPU creation, reboot/destroy paths, and dump workflows. The `KVM_UV_EVENT` instrumentation provides the primary operational signal for RC/RRC outcomes from UV calls.
