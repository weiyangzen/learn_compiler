# Research: sources/linux/arch/x86/include/asm/xen/interface_64.h

## Purpose
Supplies 64-bit x86 Xen ABI definitions: selector constants, hypervisor and mach2phys virtual ranges, segment-base selectors, 64-bit user register layout, callback encoding, and PFN/CR3 translation helpers.

## Important APIs/Data Structures
Notable items are `FLAT_*` selector macros for 32-bit and 64-bit contexts, `SEGBASE_*`, `VGCF_in_syscall`, `struct iret_context`, `struct cpu_user_regs`, `struct arch_vcpu_info`, `xen_callback_t`, `XEN_CALLBACK()`, and `xen_pfn_to_cr3()/xen_cr3_to_pfn()`.

## Control Flow
Like the 32-bit variant, the file is declarative. Consumers interpret the register and callback layouts during guest entry, event handling, and context save/restore, while the PFN/CR3 helpers encode page-table roots for Xen’s ABI.

## Dependencies
This header is pulled by `interface.h` and is tightly coupled to 64-bit Xen guest register conventions and virtual-address layout.

## Integration Points
Defines the 64-bit guest contract used by Xen-aware arch code, including syscall-in-progress state and segment-base handling relevant to long mode guests.

## Risks
Any mismatch in register ordering, virtual region constants, or callback encoding is severe because it affects core guest entry/exit paths. Long-mode guests and compat segments both depend on these values being exact.

## Test/Build Signals
Build signal is inclusion via `interface.h`. Runtime signal is stable 64-bit Xen boot, event callbacks, and correct saved-register interpretation.
