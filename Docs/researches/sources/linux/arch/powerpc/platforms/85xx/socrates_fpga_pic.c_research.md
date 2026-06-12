# Research: sources/linux/arch/powerpc/platforms/85xx/socrates_fpga_pic.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/socrates_fpga_pic.c` is an interrupt-controller glue file for this PowerPC platform area. It converts hardware-specific interrupt presentation into the Linux IRQ core model by wiring cascaded handlers, domain mappings, mask/ack operations, and early controller initialization into the platform boot path.

## Important APIs/Data Structures
Key entry points are `socrates_fpga_pic_read`, `socrates_fpga_pic_write`, `socrates_fpga_pic_get_irq`, `socrates_fpga_pic_cascade`, `socrates_fpga_pic_ack`, `socrates_fpga_pic_mask`, `socrates_fpga_pic_mask_ack`, `socrates_fpga_pic_unmask`, `socrates_fpga_pic_eoi`, `socrates_fpga_pic_set_type`, .... Important local data structures include `socrates_fpga_irq_info`, `irq_domain`, `irq_desc`, `irq_chip`, `irq_data`, `device_node`, `irq_domain_ops`. Prominent macros/constants are `SOCRATES_FPGA_NUM_IRQS`, `FPGA_PIC_IRQCFG`, `FPGA_PIC_IRQMASK`, `SOCRATES_FPGA_IRQ_MASK`. Direct header coupling is visible through includes such as `linux/irq.h`, `linux/of_address.h`, `linux/of_irq.h`, `linux/io.h`, `socrates_fpga_pic.h`.

## Control Flow
The flow begins with early interrupt initialization, then fans into chained handlers or IRQ-domain callbacks. Initialization code registers the controller, hardware IRQs are translated or acknowledged through helpers like `socrates_fpga_pic_read`, `socrates_fpga_pic_write`, `socrates_fpga_pic_get_irq`, `socrates_fpga_pic_cascade`, `socrates_fpga_pic_ack`, `socrates_fpga_pic_mask`, `socrates_fpga_pic_mask_ack`, `socrates_fpga_pic_unmask`, ..., and cascaded sources eventually dispatch into `generic_handle_irq()`.

## Dependencies
Compile-time dependencies include `linux/irq.h`, `linux/of_address.h`, `linux/of_irq.h`, `linux/io.h`, `socrates_fpga_pic.h`. Device-tree bindings or compatible strings referenced directly include `socrates_fpga_pic.h`.

## Integration Points
It sits between platform interrupt hardware and the generic Linux IRQ subsystem via `irq_chip`, `irq_domain`, or chained-handler registration.

## Risks
This code runs very early or touches privileged hardware state, so mistakes usually fail as hangs, lost interrupts, bad CPU bring-up, inaccessible flash, or devices that never probe. The main risks are hard-coded register sequencing, strong assumptions about device-tree layout, and limited recovery once a board-specific initialization step has partially completed.

## Test/Build Signals
There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
