# Research: sources/linux/arch/mips/include/uapi/asm/kvm.h

## Purpose
Defines the MIPS KVM userspace ABI: register ID namespaces, core register sets, FPU state, debug structures, and interrupt injection layout. It is the contract between `qemu`/VMMs and the in-kernel MIPS KVM implementation.

## Important APIs/Data Structures
Key structs: `struct kvm_regs`, `struct kvm_fpu`, `struct kvm_debug_exit_arch`, `struct kvm_guest_debug_arch`, `struct kvm_sync_regs`, `struct kvm_sregs`, `struct kvm_mips_interrupt`. Prominent macros/constants: `__LINUX_KVM_MIPS_H`, `KVM_COALESCED_MMIO_PAGE_OFFSET`, `KVM_REG_MIPS_GP`, `KVM_REG_MIPS_CP0`, `KVM_REG_MIPS_KVM`, `KVM_REG_MIPS_FPU`, `KVM_REG_MIPS_R0`, `KVM_REG_MIPS_R1`, `KVM_REG_MIPS_R2`, `KVM_REG_MIPS_R3`, `KVM_REG_MIPS_R4`, `KVM_REG_MIPS_R5`.

## Control Flow
Declarative, but the register-ID macro space drives runtime `KVM_GET/SET_*` behavior and capability negotiation in VMMs.

## Dependencies
Direct dependencies: `linux/types.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by userspace virtualization stacks and kernel KVM code that interprets the exported structures and register IDs.

## Risks
Very high ABI sensitivity. Layout or ID changes break VM save/restore, debugging, or guest interrupt control.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
