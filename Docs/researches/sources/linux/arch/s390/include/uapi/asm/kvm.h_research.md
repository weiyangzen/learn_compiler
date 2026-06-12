# Research: sources/linux/arch/s390/include/uapi/asm/kvm.h

## Purpose

Defines the s390 KVM userspace ABI, including guest memory, interrupt, PV, CPU model, and migration control structures.

## Important APIs/Data Structures

- Primary data structures: `struct kvm_s390_skeys`, `struct kvm_s390_cmma_log`, `struct kvm_s390_mem_op`, `struct kvm_s390_psw`, `struct kvm_s390_interrupt`, `struct kvm_s390_io_info`, ....
- Enumerations: `enum pv_cmd_dmp_id`, `enum pv_cmd_info_id`, `enum pv_cmd_id`.
- Key macros/constants: `__LINUX_KVM_S390_H`, `__KVM_S390`, `KVM_S390_CMMA_PEEK`, `KVM_S390_RESET_POR`, `KVM_S390_RESET_CLEAR`, `KVM_S390_RESET_SUBSYSTEM`, `KVM_S390_RESET_CPU_INIT`, `KVM_S390_RESET_IPL`, ....
- Direct dependencies pulled into the interface: `<linux/types.h>`.

## Control Flow

The header itself contains no runtime logic; the control flow lives in userspace issuing the declared ioctls or ABI records and in kernel subsystems decoding those structures field-for-field. The important property here is stable layout rather than local branching.

## Dependencies

It directly depends on `<linux/types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Because it sits under `uapi`, every included dependency also affects exported ABI cleanliness and header-install compatibility.

## Integration Points

This file integrates at the kernel/userspace boundary. Tools, runtimes, hypervisors, or management utilities compile against the exported constants and structures here, while the corresponding s390 kernel subsystem must interpret them without breaking field order, size, or ioctl numbering.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. Because the header touches user memory, incorrect size checks or exception-table wiring would have direct correctness and security impact. This is exported ABI, so renaming fields, changing sizes, or reassigning ioctl numbers can break existing userspace even when the kernel still builds.

## Test/Build Signals

The strongest signal is clean header export and successful userspace compilation against the installed header, since this file primarily defines ABI rather than executable logic. The source itself is 622 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
