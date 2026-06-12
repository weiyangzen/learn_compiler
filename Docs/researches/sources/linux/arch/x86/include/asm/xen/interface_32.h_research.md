# Research: sources/linux/arch/x86/include/asm/xen/interface_32.h

## Purpose
Defines 32-bit x86 Xen ABI details such as segment selectors, hypervisor virtual address windows, 32-bit register frame layout, callback descriptors, and PFN/CR3 translation helpers.

## Important APIs/Data Structures
Important definitions include `FLAT_*` segment selectors, `TRAP_INSTR`, `__MACH2PHYS_VIRT_*`, `__HYPERVISOR_VIRT_START`, `struct cpu_user_regs`, `tsc_timestamp_t`, `struct arch_vcpu_info`, `struct xen_callback`, `XEN_CALLBACK()`, and `xen_pfn_to_cr3()/xen_cr3_to_pfn()`.

## Control Flow
No executable code beyond macros. Consumers use these definitions to build 32-bit Xen callback entry points, convert page-frame identifiers into Xen’s CR3 encoding, and marshal register state between Linux and Xen.

## Dependencies
Pure ABI header used under the larger `interface.h` umbrella. It must stay synchronized with Xen’s 32-bit guest expectations.

## Integration Points
Supports 32-bit Xen PV/HVM guest execution, especially callback setup, saved register context, and machine-to-physical address translation semantics.

## Risks
Selector, CR3-encoding, or callback-layout drift would immediately break 32-bit guest entry/exit or MMU state handling. Because this is compat-sensitive, regressions can affect legacy guests even if 64-bit builds still work.

## Test/Build Signals
Build signal is inclusion through `interface.h`. Runtime signal is successful 32-bit Xen guest boot and exception/callback handling.
