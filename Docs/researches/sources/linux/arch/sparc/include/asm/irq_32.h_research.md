# Research: sources/linux/arch/sparc/include/asm/irq_32.h

## Purpose
Defines the basic SPARC32 interrupt namespace size and exports the sun4d SBI IRQ initialization hook.

## Important APIs/Data Structures
- `NR_IRQS` is fixed at 64.
- `irq_canonicalize(irq)` is an identity macro.
- Exports `sun4d_init_sbi_irq()` and `NO_IRQ`.

## Control Flow
This header provides the static numbering envelope; platform bringup calls `sun4d_init_sbi_irq()` to install the sun4d-specific controller setup.

## Dependencies
- Includes `<linux/interrupt.h>`.

## Integration Points
Interrupt controller setup, generic IRQ allocation tables, and sun4d platform initialization consume these definitions.

## Risks
The main risk is under-sizing `NR_IRQS` relative to real platforms, which would break descriptor allocation. The comment notes this was chosen conservatively for sun4d.

## Test/Build Signals
Build signal is successful IRQ subsystem compilation on SPARC32. Runtime signal is working interrupt enumeration and delivery on sun4d-class systems.
