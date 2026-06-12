# Research: sources/linux/arch/powerpc/platforms/8xx/pic.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/pic.c` is an interrupt-controller glue file for this PowerPC platform area. It converts hardware-specific interrupt presentation into the Linux IRQ core model by wiring cascaded handlers, domain mappings, mask/ack operations, and early controller initialization into the platform boot path.

## Important APIs/Data Structures
Key entry points are `mpc8xx_irqd_to_bit`, `mpc8xx_unmask_irq`, `mpc8xx_mask_irq`, `mpc8xx_ack`, `mpc8xx_end_irq`, `mpc8xx_set_irq_type`, `mpc8xx_get_irq`, `mpc8xx_pic_host_map`, `mpc8xx_pic_host_xlate`, `mpc8xx_pic_init`. Important local data structures include `irq_domain`, `irq_data`, `irq_chip`, `device_node`, `irq_domain_ops`, `resource`. Prominent macros/constants are `PIC_VEC_SPURRIOUS`. Direct header coupling is visible through includes such as `linux/kernel.h`, `linux/stddef.h`, `linux/sched.h`, `linux/signal.h`, `linux/irq.h`, `linux/dma-mapping.h`, `linux/of_address.h`, `linux/of_irq.h`, ....

## Control Flow
The flow begins with early interrupt initialization, then fans into chained handlers or IRQ-domain callbacks. Initialization code registers the controller, hardware IRQs are translated or acknowledged through helpers like `mpc8xx_irqd_to_bit`, `mpc8xx_unmask_irq`, `mpc8xx_mask_irq`, `mpc8xx_ack`, `mpc8xx_end_irq`, `mpc8xx_set_irq_type`, `mpc8xx_get_irq`, `mpc8xx_pic_host_map`, ..., and cascaded sources eventually dispatch into `generic_handle_irq()`.

## Dependencies
Compile-time dependencies include `linux/kernel.h`, `linux/stddef.h`, `linux/sched.h`, `linux/signal.h`, `linux/irq.h`, `linux/dma-mapping.h`, `linux/of_address.h`, `linux/of_irq.h`, `asm/irq.h`, `asm/io.h`, .... Device-tree bindings or compatible strings referenced directly include `fsl,pq1-pic`.

## Integration Points
It sits between platform interrupt hardware and the generic Linux IRQ subsystem via `irq_chip`, `irq_domain`, or chained-handler registration.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
