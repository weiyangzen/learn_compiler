# Research: sources/linux/arch/riscv/mm/physaddr.c

## Purpose
This file implements the core virtual-to-physical and physical-to-virtual translation helpers for RISC-V kernel addresses, with extra debug checking around which address classes are legal inputs.

## Important APIs/Data Structures
The exported interfaces are `__virt_to_phys()`, `__phys_addr_symbol()`, `linear_mapping_va_to_pa()`, and `linear_mapping_pa_to_va()`. All of them rely on the global `kernel_map` structure, especially `virt_addr`, `size`, and `va_pa_offset`, plus architecture predicates like `is_linear_mapping()` and `is_kernel_mapping()`.

## Control Flow
`__virt_to_phys()` warns if the caller passes an address outside the linear mapping or kernel image mapping, then performs the raw conversion with `__va_to_pa_nodebug()`. `__phys_addr_symbol()` is stricter: it validates that the supplied symbol lies inside the mapped kernel image interval and then converts it. The linear-mapping helpers require `kernel_map.va_pa_offset` to be initialized and then apply that offset in either direction.

## Dependencies
This logic depends on section/layout state from `<asm/sections.h>`, page constants from `<asm/page.h>`, MM debug macros, and the architecture's `kernel_map` definition. It is tightly coupled to how RISC-V distinguishes the kernel image mapping from the linear/direct mapping.

## Integration Points
These helpers are central plumbing for low-level MM code, cache-management code, boot-time mapping code, and any architecture component that needs stable conversions for kernel addresses. The exported symbols make them part of the wider kernel address-translation contract.

## Risks
The main risk is misuse with an address that does not belong to the supported kernel regions. `__virt_to_phys()` only warns, so bad callers can still obtain nonsensical translations. The linear-mapping helpers hard-fail with `BUG_ON()` if the VA/PA offset is unavailable, which is appropriate for early-boot misuse but catastrophic if reached unexpectedly later.

## Test/Build Signals
The file exports all four helpers and contains both warning-time and bug-on validation. Successful boot and correct behavior in code paths that use `virt_to_phys()`, `__pa_symbol()`, or direct-map conversions are the practical runtime signals.
