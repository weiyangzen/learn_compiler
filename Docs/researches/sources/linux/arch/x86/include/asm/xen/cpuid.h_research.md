# Research: sources/linux/arch/x86/include/asm/xen/cpuid.h

## Purpose
Publishes Xen-specific CPUID leaves and bit assignments used to identify Xen and decode paravirtualized or HVM capabilities from standard x86 CPUID probing.

## Important APIs/Data Structures
Important constants are `XEN_CPUID_FIRST_LEAF`, `XEN_CPUID_LEAF(i)`, signature register values, feature bits like `XEN_CPUID_FEAT1_MMU_PT_UPDATE_PRESERVE_AD`, TSC behavior flags, HVM capability bits such as `XEN_HVM_CPUID_APIC_ACCESS_VIRT`, `XEN_HVM_CPUID_UPCALL_VECTOR`, and `XEN_CPUID_MACHINE_ADDRESS_WIDTH_MASK`.

## Control Flow
No runtime code is defined here. Consumers read the Xen CPUID base leaf, compare signature registers against `XEN_SIGNATURE`, then branch on per-leaf feature bits to enable or disable paravirtualized MMU, TSC, APIC virtualization, event-channel vectoring, and address-width handling.

## Dependencies
Pure macro header with no local includes. It is semantically paired with Xen hypervisor discovery in `hypervisor.h` and with Xen boot/runtime code that issues CPUID.

## Integration Points
Feeds Xen guest detection and capability negotiation for both PV and HVM guests. It is one of the low-level contracts that align Linux’s Xen backend with Xen’s public ABI.

## Risks
Bit drift between the header and hypervisor behavior would silently misconfigure virtualization features. TSC mode and APIC virtualization flags are particularly sensitive because wrong interpretation can break timekeeping or interrupt delivery.

## Test/Build Signals
Build signal is simple inclusion by Xen-aware code paths. Runtime validation comes from successful Xen guest boot with correct CPUID exposure, stable clocks, and expected APIC/event-channel behavior.
