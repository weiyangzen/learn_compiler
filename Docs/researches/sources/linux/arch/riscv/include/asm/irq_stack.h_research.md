# Research: sources/linux/arch/riscv/include/asm/irq_stack.h

## Purpose
This header provides interrupt management for the RISC-V Linux port, with its visible interface centered on `_ASM_RISCV_IRQ_STACK_H`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Important data shapes include structs `struct pt_regs`.
- Notable macros/constants: `_ASM_RISCV_IRQ_STACK_H`.
- The interface is largely injected into includers through `static inline` helpers rather than exported out-of-line functions.

## Control Flow
This file does not own a large standalone execution pipeline; its behavior is exposed through declarations, macros, or inline helpers that surrounding kernel code invokes. The main control split is compile-time selection through ifndef  _ASM_RISCV_IRQ_STACK_H, ifdef  CONFIG_VMAP_STACK.

## Dependencies
- Direct includes: `linux/bug.h`, `linux/gfp.h`, `linux/kconfig.h`, `linux/vmalloc.h`, `linux/pgtable.h`, `asm/thread_info.h`.
- Important build-time gates: `CONFIG_VMAP_STACK`.

## Integration Points
Integration happens through neighbor headers such as `linux/bug.h`, `linux/gfp.h`, `linux/kconfig.h`, `linux/vmalloc.h`, `linux/pgtable.h`; type contracts like `struct pt_regs`; macro-based inclusion sites using `_ASM_RISCV_IRQ_STACK_H`. In practice this places the file inside the RISC-V interrupt management layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_VMAP_STACK`, so cross-config architecture builds matter here.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
