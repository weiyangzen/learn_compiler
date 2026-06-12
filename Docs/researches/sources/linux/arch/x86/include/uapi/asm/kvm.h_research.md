# Research: sources/linux/arch/x86/include/uapi/asm/kvm.h

## Purpose
Defines the primary x86 KVM userspace ABI, covering vCPU register state, interrupt and LAPIC models, MSR/CPUID exchange, debug state, nested virtualization state, Xen emulation, SEV/SNP/TDX commands, and various x86-specific KVM extensions.

## Important APIs/Data Structures
The header is densely populated. Key structures include `kvm_regs`, `kvm_sregs`, `kvm_sregs2`, `kvm_fpu`, `kvm_msrs`, `kvm_cpuid2`, `kvm_vcpu_events`, `kvm_debugregs`, `kvm_xsave`, `kvm_xcrs`, `kvm_sync_regs`, `kvm_nested_state`, `kvm_xen_hvm_config`, `kvm_xen_hvm_attr`, `kvm_xen_vcpu_attr`, `kvm_sev_*`, `kvm_tdx_*`, and many exit/quirk/capability constants.

## Control Flow
Userspace VMMs use these structures through KVM ioctls to configure VM state, inject events, exchange CPUID/MSR data, manage nested virtualization, and negotiate confidential-computing features. The header itself has no logic, but it encodes the data flow for nearly every x86-specific KVM ioctl payload.

## Dependencies
Depends on core Linux UAPI headers plus architecture companions like `svm.h`, `vmx.h`, and `kvm_para.h` in adjacent workflows. It is closely coupled to KVM’s in-kernel ioctl implementation.

## Integration Points
This is a major integration surface between userspace hypervisors such as QEMU and the x86 KVM kernel subsystem. It also bridges KVM with Xen emulation, Hyper-V eventfds, PMU filtering, x2APIC controls, SEV/SNP, and TDX support.

## Risks
Extremely high ABI sensitivity. Structure sizes, union layouts, flag definitions, and nested/confidential-computing payloads must remain exact. Regressions can corrupt guest state, break migration, or compromise security/isolation guarantees.

## Test/Build Signals
Build signal is any x86 KVM userspace or kernel compilation that includes this header. Runtime signal is broad: VM creation, guest execution, live migration, nested virtualization, Xen emulation, and SEV/TDX initialization all depend on this ABI behaving correctly.
