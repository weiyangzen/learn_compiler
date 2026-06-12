# Research: sources/linux/arch/riscv/include/asm/irq_work.h

## Purpose
This header provides the architecture-level answer for whether `irq_work` can raise an interrupt on RISC-V. The implementation is intentionally tiny and ties the answer directly to SMP support.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `arch_irq_work_has_interrupt`.
- Notable macros/constants: `_ASM_RISCV_IRQ_WORK_H`.

## Control Flow
This file exposes behavior through helpers such as `arch_irq_work_has_interrupt`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_IRQ_WORK_H.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
Integration happens through callers of `arch_irq_work_has_interrupt`. In practice this places the file inside the RISC-V interrupt management layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Symbol signal: successful builds should preserve the callable surface around `arch_irq_work_has_interrupt`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
