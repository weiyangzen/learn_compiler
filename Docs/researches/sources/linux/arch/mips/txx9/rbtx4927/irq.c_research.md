# Research: sources/linux/arch/mips/txx9/rbtx4927/irq.c

## Purpose
Implements low-level interrupt setup and dispatch for the platform described by `sources/linux/arch/mips/txx9/rbtx4927/irq.c`, including mask/unmask policy and routing into generic Linux IRQ handlers.

## Important APIs/Data Structures
- function `toshiba_rbtx4927_irq_nested()` calling `readb, unlikely, __fls8`
- function `toshiba_rbtx4927_irq_ioc_enable()` calling `readb, writeb`
- function `toshiba_rbtx4927_irq_ioc_disable()` calling `readb, writeb, mmiowb`
- function `toshiba_rbtx4927_irq_ioc_init()` calling `writeb, irq_set_chip_and_handler, irq_set_chained_handler`
- function `rbtx4927_irq_dispatch()` calling `txx9_irq, toshiba_rbtx4927_irq_nested`
- function `rbtx4927_irq_setup()` calling `tx4927_irq_init, toshiba_rbtx4927_irq_ioc_init, irq_set_irq_type`
- macro `TOSHIBA_RBTX4927_IOC_NAME`

## Control Flow
- Top-level execution visible in this file follows the function order: `toshiba_rbtx4927_irq_nested()` -> `readb, unlikely, __fls8`; `toshiba_rbtx4927_irq_ioc_enable()` -> `readb, writeb`; `toshiba_rbtx4927_irq_ioc_disable()` -> `readb, writeb, mmiowb`; `toshiba_rbtx4927_irq_ioc_init()` -> `writeb, irq_set_chip_and_handler, irq_set_chained_handler`; `rbtx4927_irq_dispatch()` -> `txx9_irq, toshiba_rbtx4927_irq_nested`; `rbtx4927_irq_setup()` -> `tx4927_irq_init, toshiba_rbtx4927_irq_ioc_init, irq_set_irq_type`.

## Dependencies
- Included headers: `linux/init.h`, `linux/types.h`, `linux/interrupt.h`, `linux/irq.h`, `asm/io.h`, `asm/mipsregs.h`, `asm/txx9/generic.h`, `asm/txx9/rbtx4927.h`.
- Subsystem dependencies are visible through calls such as `irq_set_chip_and_handler`, `irq_set_chained_handler`.

## Integration Points
- Binds hardware IRQ lines to Linux irq_chip/handler pairs.
- Hooks a parent IRQ into a chained controller path.

## Risks
- IRQ code here is latency-sensitive and easy to deadlock or misroute if mask/ack ordering or CPU affinity assumptions change.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
