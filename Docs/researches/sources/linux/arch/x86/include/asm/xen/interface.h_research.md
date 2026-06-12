# Research: sources/linux/arch/x86/include/asm/xen/interface.h

## Purpose
Provides the primary x86 Xen public interface glue shared between Linux and Xen ABI definitions. It defines guest handle conventions, x86 Xen scalar types, virtual address constants, trap and vCPU context structures, and Xen PMU context layouts.

## Important APIs/Data Structures
Key constructs include `DEFINE_GUEST_HANDLE`, `GUEST_HANDLE(name)`, `xen_pfn_t`, `xen_ulong_t`, `struct trap_info`, `struct arch_shared_info`, `struct vcpu_guest_context`, PMU structures like `struct xen_pmu_arch`, and instruction-emulation helpers such as `XEN_EMULATE_PREFIX` and `XEN_CPUID`.

## Control Flow
This file is declarative: control flow happens in its consumers. The layout establishes how Linux fills trap tables, vCPU register context, PMU state, and guest handles before handing them to Xen or interpreting data returned by Xen.

## Dependencies
Includes 32-bit and 64-bit Xen interface specializations plus `pvclock-abi.h` and `emulate_prefix.h`. It is the arch-specific companion to Xen’s public x86 interface definitions.

## Integration Points
Used whenever Linux needs to exchange vCPU context, shared-info state, PMU samples, or guest pointers with Xen. It ties Linux’s build to Xen’s stable public ABI across both 32-bit and 64-bit guest modes.

## Risks
Structure packing and bit definitions are ABI-critical; a mismatch would break guest entry, trap handling, PMU sampling, or shared-info interpretation. Guest-handle semantics also need to stay correct across native, compat, and Xen toolstack interactions.

## Test/Build Signals
Build signal is widespread inclusion by Xen arch code. Runtime signal is correct trap registration, context switching, shared-info access, and PMU virtualization under Xen.
