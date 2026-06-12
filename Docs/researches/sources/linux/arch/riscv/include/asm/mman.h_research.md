# Research: sources/linux/arch/riscv/include/asm/mman.h

## Purpose
This header provides memory-management support for the RISC-V Linux port, with its visible interface centered on `arch_calc_vm_prot_bits`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_calc_vm_prot_bits`.
- Notable macros/constants: `__ASM_MMAN_H__`, `arch_calc_vm_prot_bits`.

## Control Flow
This file exposes behavior through helpers such as `arch_calc_vm_prot_bits`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  __ASM_MMAN_H__.

## Dependencies
- Direct includes: `linux/compiler.h`, `linux/types.h`, `linux/mm.h`, `uapi/asm/mman.h`.

## Integration Points
Integration happens through callers of `arch_calc_vm_prot_bits`; neighbor headers such as `linux/compiler.h`, `linux/types.h`, `linux/mm.h`, `uapi/asm/mman.h`. In practice this places the file inside the RISC-V memory-management support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `arch_calc_vm_prot_bits`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
