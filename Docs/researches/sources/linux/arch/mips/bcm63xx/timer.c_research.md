# Research: sources/linux/arch/mips/bcm63xx/timer.c

## Purpose
Implements BCM63xx timer registration and countdown APIs around the SoC timer block.

## Important APIs/Data Structures
- Key functions: `timer_interrupt()`, `bcm63xx_timer_enable()`, `bcm63xx_timer_disable()`, `bcm63xx_timer_register()`, `bcm63xx_timer_unregister()`, `bcm63xx_timer_countdown()`, `bcm63xx_timer_set()`, `bcm63xx_timer_init()`
- Data structures/types: `struct clk`, `struct timer_data`
- Exported symbols: `bcm63xx_timer_enable`, `bcm63xx_timer_disable`, `bcm63xx_timer_register`, `bcm63xx_timer_unregister`, `bcm63xx_timer_countdown`, `bcm63xx_timer_set`

## Control Flow
`bcm63xx_timer_init()` runs as an `arch_initcall()` to initialize the timer block. Exported helpers register/unregister callbacks, enable or disable timer channels, program countdown values, and deliver interrupts through `timer_interrupt()`.

## Dependencies
- Headers: `<linux/kernel.h>`, `<linux/err.h>`, `<linux/init.h>`, `<linux/export.h>`, `<linux/spinlock.h>`, `<linux/interrupt.h>`, `<linux/clk.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_io.h>`, `<bcm63xx_timer.h>`, `<bcm63xx_regs.h>`
- Representative call dependencies: `timer_interrupt()` -> `raw_spin_lock()`, `bcm_timer_readl()`, `bcm_timer_writel()`, `raw_spin_unlock()`, `TIMER_IRQSTAT_TIMER_CAUSE()`, `cb()`; `bcm63xx_timer_enable()` -> `raw_spin_lock_irqsave()`, `bcm_timer_readl()`, `TIMER_CTLx_REG()`, `bcm_timer_writel()`, `TIMER_IRQSTAT_TIMER_IR_EN()`, `raw_spin_unlock_irqrestore()`; `bcm63xx_timer_disable()` -> `raw_spin_lock_irqsave()`, `bcm_timer_readl()`, `TIMER_CTLx_REG()`, `bcm_timer_writel()`, `TIMER_IRQSTAT_TIMER_IR_EN()`, `raw_spin_unlock_irqrestore()`; `bcm63xx_timer_register()` -> `raw_spin_lock_irqsave()`, `raw_spin_unlock_irqrestore()`

## Integration Points
Exports timer services for other BCM63xx code and relies on IRQ setup to deliver timer interrupts.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `arch_initcall(bcm63xx_timer_init)`.
