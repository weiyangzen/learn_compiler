# Research: sources/linux/tools/arch/x86/include/uapi/asm/kvm.h

## Purpose
`kvm.h` defines the x86-specific user ABI for KVM ioctls, vCPU state, interrupt controllers, CPUID/MSR handling, nested virtualization state, Xen emulation attributes, SEV/SNP, TDX, PMU filters, and x86 VM types.

## Important APIs/Data Structures
- IRQ and exception vector constants define architectural interrupt numbering.
- Feature macros such as `__KVM_HAVE_PIT`, `__KVM_HAVE_XSAVE`, and `__KVM_HAVE_XCRS` select x86-specific KVM capabilities.
- Core state structs include `kvm_regs`, `kvm_sregs`, `kvm_sregs2`, `kvm_fpu`, `kvm_lapic_state`, `kvm_vcpu_events`, `kvm_debugregs`, `kvm_xsave`, and `kvm_xcrs`.
- Configuration structs include CPUID, MSR list/filter, PIT/PIC/IOAPIC, PMU event filters, Xen HVM attributes, nested VMX/SVM state, SEV/SNP commands, and TDX commands.
- Register-ID macros encode x86 MSR and KVM-defined registers for the one-reg API.

## Control Flow
There is no runtime control flow. The file defines ioctl payload layouts, flags, and macro expressions that user-space VMMs and KVM use to exchange state.

## Dependencies
- Includes Linux UAPI integer, ioctl, bit, const, and flexible-array helpers.
- The structs are ABI and must match kernel KVM implementation expectations.
- Some definitions depend on x86 virtualization architectures: PIC/IOAPIC/APIC, VMX, SVM, SEV/SNP, Xen, Hyper-V, and TDX.

## Integration Points
- User-space VMMs include this header through `<linux/kvm.h>` or architecture UAPI paths.
- KVM kernel code interprets these structures for `KVM_GET_*`, `KVM_SET_*`, capability, and device-attribute ioctls.
- Tooling that inspects guest state, nested state, encrypted VM launch data, or CPUID/MSR capabilities relies on the exact layout.

## Risks
- This is UAPI: field reordering, size changes, or changed numeric values can break existing VMMs.
- Flexible arrays and pointer-sized user addresses require careful 32/64-bit compatibility handling.
- Comments warn that synchronized register fields can be malicious and must be read defensively by KVM.
- New confidential-computing or nested-virtualization features increase compatibility surface.

## Test/Build Signals
- UAPI selftests and KVM userspace tests should compile against this header.
- ABI checks should verify struct sizes, offsets, ioctl numbers inherited from users, and flag values.
- Runtime signals include successful VM creation, vCPU state get/set, CPUID/MSR programming, nested state migration, and SEV/SNP/TDX launch flows where supported.
