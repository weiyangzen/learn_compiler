# Research: sources/linux/arch/powerpc/platforms/8xx/cpm1-ic.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/cpm1-ic.c` is an interrupt-controller glue file for this PowerPC platform area. It converts hardware-specific interrupt presentation into the Linux IRQ core model by wiring cascaded handlers, domain mappings, mask/ack operations, and early controller initialization into the platform boot path.

## Important APIs/Data Structures
Key entry points are `cpm_mask_irq`, `cpm_unmask_irq`, `cpm_end_irq`, `cpm_get_irq`, `cpm_cascade`, `cpm_pic_host_map`, `cpm_pic_probe`, `cpm_pic_init`, `cpm_error_interrupt`, `cpm_error_probe`, .... Important local data structures include `cpm_pic_data`, `irq_domain`, `irq_data`, `irq_chip`, `irq_desc`, `irq_domain_ops`, `platform_device`, `device`, .... Direct header coupling is visible through includes such as `linux/kernel.h`, `linux/interrupt.h`, `linux/irqdomain.h`, `linux/platform_device.h`, `asm/cpm1.h`.

## Control Flow
The flow begins with early interrupt initialization, then fans into chained handlers or IRQ-domain callbacks. Initialization code registers the controller, hardware IRQs are translated or acknowledged through helpers like `cpm_mask_irq`, `cpm_unmask_irq`, `cpm_end_irq`, `cpm_get_irq`, `cpm_cascade`, `cpm_pic_host_map`, `cpm_pic_probe`, `cpm_pic_init`, ..., and cascaded sources eventually dispatch into `generic_handle_irq()`.

## Dependencies
Compile-time dependencies include `linux/kernel.h`, `linux/interrupt.h`, `linux/irqdomain.h`, `linux/platform_device.h`, `asm/cpm1.h`. Device-tree bindings or compatible strings referenced directly include `fsl,cpm1-pic`, `cpm-pic`, `fsl,cpm1`, `cpm`, `cpm-error`.

## Integration Points
It sits between platform interrupt hardware and the generic Linux IRQ subsystem via `irq_chip`, `irq_domain`, or chained-handler registration.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
Runtime presence is signaled by registrations such as `arch_initcall(cpm_pic_init)`, `subsys_initcall(cpm_error_init)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
