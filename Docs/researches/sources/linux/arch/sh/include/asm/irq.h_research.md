# Research: sources/linux/arch/sh/include/asm/irq.h

## Purpose
Defines the SH IRQ numbering, canonical interrupt constants, and declarations shared across IRQ controller code.

## Important APIs/Data Structures
- Primary callable routines include `make_imask_irq`, `init_IRQ`, `migrate_irqs`, `do_IRQ`, `irq_ctx_init`, `irq_ctx_exit`, `irq_lookup`, `irq_finish`, ....
- Important macros and constants include `__ASM_SH_IRQ_H`, `NO_IRQ_IGNORE`, `irq_demux(irq)`, `irq_lookup(irq)`, `irq_finish(irq)`.
- Direct include dependencies visible in the file are `<linux/cpumask.h>`, `<asm/machvec.h>`, `<asm-generic/irq.h>`.

## Control Flow
- The file's executable flow is concentrated in `make_imask_irq`, `init_IRQ`, `migrate_irqs`, `do_IRQ`, `irq_ctx_init`, `irq_ctx_exit`, ..., which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/cpumask.h>`, `<asm/machvec.h>`, `<asm-generic/irq.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_INTC_BALANCING`, `CONFIG_IRQSTACKS`.
- Cross-file linkage is visible through extern declarations like `irq_ctx_init`, `irq_ctx_exit`, `irq_lookup`, `irq_finish`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- IRQ controller code and low-level entry paths depend on these constants or helpers to route and acknowledge interrupts correctly.

## Risks
- IRQ flag or controller bugs can lose interrupts, wedge the system in masked state, or recurse unexpectedly in entry code.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `make_imask_irq`, `init_IRQ`, `migrate_irqs`, `do_IRQ`, `irq_ctx_init`, `irq_ctx_exit`, ....
- File shape signal: this header is 51 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
