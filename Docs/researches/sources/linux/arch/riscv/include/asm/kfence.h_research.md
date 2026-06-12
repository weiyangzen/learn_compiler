# Research: sources/linux/arch/riscv/include/asm/kfence.h

## Purpose
This header provides memory-management support for the RISC-V Linux port, with its visible interface centered on `arch_kfence_init_pool`, `kfence_protect_page`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_kfence_init_pool`, `kfence_protect_page`.
- Notable macros/constants: `_ASM_RISCV_KFENCE_H`.

## Control Flow
This file exposes behavior through helpers such as `arch_kfence_init_pool`, `kfence_protect_page`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_KFENCE_H.

## Dependencies
- Direct includes: `linux/kfence.h`, `linux/pfn.h`, `asm-generic/pgalloc.h`, `asm/pgtable.h`.

## Integration Points
Integration happens through callers of `arch_kfence_init_pool`, `kfence_protect_page`; neighbor headers such as `linux/kfence.h`, `linux/pfn.h`, `asm-generic/pgalloc.h`, `asm/pgtable.h`. In practice this places the file inside the RISC-V memory-management support layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `arch_kfence_init_pool`, `kfence_protect_page`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
