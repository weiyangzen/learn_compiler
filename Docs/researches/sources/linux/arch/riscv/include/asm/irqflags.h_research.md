# Research: sources/linux/arch/riscv/include/asm/irqflags.h

## Purpose
This header provides interrupt management for the RISC-V Linux port, with its visible interface centered on `arch_local_save_flags`, `arch_local_irq_enable`, `arch_local_irq_disable`, `arch_local_irq_save`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_local_save_flags`, `arch_local_irq_enable`, `arch_local_irq_disable`, `arch_local_irq_save`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`, `arch_local_irq_restore`.
- Notable macros/constants: `_ASM_RISCV_IRQFLAGS_H`.

## Control Flow
This file exposes behavior through helpers such as `arch_local_save_flags`, `arch_local_irq_enable`, `arch_local_irq_disable`, `arch_local_irq_save`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_IRQFLAGS_H.

## Dependencies
- Direct includes: `asm/csr.h`.

## Integration Points
Integration happens through callers of `arch_local_save_flags`, `arch_local_irq_enable`, `arch_local_irq_disable`, `arch_local_irq_save`, `arch_irqs_disabled_flags`; neighbor headers such as `asm/csr.h`. In practice this places the file inside the RISC-V interrupt management layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `arch_local_save_flags`, `arch_local_irq_enable`, `arch_local_irq_disable`, `arch_local_irq_save`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
