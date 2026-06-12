# Research: sources/linux/arch/powerpc/platforms/86xx/pic.c

## Purpose
`sources/linux/arch/powerpc/platforms/86xx/pic.c` is an interrupt-controller glue file for this PowerPC platform area. It converts hardware-specific interrupt presentation into the Linux IRQ core model by wiring cascaded handlers, domain mappings, mask/ack operations, and early controller initialization into the platform boot path.

## Important APIs/Data Structures
Key entry points are `mpc86xx_8259_cascade`, `mpc86xx_init_irq`. Important local data structures include `irq_desc`, `irq_chip`, `device_node`, `mpic`. Direct header coupling is visible through includes such as `linux/stddef.h`, `linux/kernel.h`, `linux/interrupt.h`, `linux/of.h`, `linux/of_irq.h`, `asm/mpic.h`, `asm/i8259.h`, `mpc86xx.h`.

## Control Flow
The flow begins with early interrupt initialization, then fans into chained handlers or IRQ-domain callbacks. Initialization code registers the controller, hardware IRQs are translated or acknowledged through helpers like `mpc86xx_8259_cascade`, `mpc86xx_init_irq`, and cascaded sources eventually dispatch into `generic_handle_irq()`.

## Dependencies
Compile-time dependencies include `linux/stddef.h`, `linux/kernel.h`, `linux/interrupt.h`, `linux/of.h`, `linux/of_irq.h`, `asm/mpic.h`, `asm/i8259.h`, `mpc86xx.h`. Visible config gates include `CONFIG_PPC_I8259`. Device-tree bindings or compatible strings referenced directly include `chrp,iic`.

## Integration Points
It sits between platform interrupt hardware and the generic Linux IRQ subsystem via `irq_chip`, `irq_domain`, or chained-handler registration.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_PPC_I8259`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
