# Research: sources/linux/arch/x86/include/uapi/asm/kvm_para.h

## Purpose
Defines the paravirtual KVM guest ABI: CPUID feature bits, KVM-specific MSRs, steal-time structures, async page-fault state, GPA mapping flags, and legacy MMU op structures.

## Important APIs/Data Structures
Important constants are `KVM_CPUID_SIGNATURE`, `KVM_CPUID_FEATURES`, `KVM_FEATURE_*` bits, MSRs like `MSR_KVM_SYSTEM_TIME_NEW` and `MSR_KVM_STEAL_TIME`, plus data structures `kvm_steal_time`, `kvm_clock_pairing`, `kvm_mmu_op_*`, and `kvm_vcpu_pv_apf_data`.

## Control Flow
Guests discover KVM through CPUID, then enable paravirtual facilities by programming KVM MSRs or issuing the encoded MMU operations. Async page-fault and steal-time structures are shared-memory data paths that the kernel updates and the guest reads.

## Dependencies
Includes `linux/types.h` and semantically pairs with x86 guest code and the larger KVM UAPI in `kvm.h`.

## Integration Points
Bridges guest kernels and the KVM hypervisor for timekeeping, PV EOI, async page faults, TLB flush cooperation, GPA range encryption mapping, and migration readiness hints.

## Risks
Misreported feature bits or wrong MSR layout breaks guest/hypervisor negotiation. Timekeeping and async page-fault definitions are especially sensitive because they affect correctness and performance under virtualization.

## Test/Build Signals
Build signal is inclusion by KVM guest code and userspace tools. Runtime signal is stable paravirtual clocks, steal-time accounting, APF delivery, and PV interrupt/TLB behavior inside KVM guests.
