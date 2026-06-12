# Research: sources/linux/arch/m68k/virt/ints.c

## Purpose
This source implements support for the m68k virtual platform in `sources/linux/arch/m68k/virt/ints.c`. It wires emulated devices or boot metadata into generic kernel interfaces.

## Important APIs/Data Structures
Key routines: gfpic_read, gfpic_write, virt_irq_enable, virt_irq_disable, virt_irq_startup, virt_nmi_handler, goldfish_pic_irq, virt_init_IRQ. Important constants/macros: GFPIC_REG_IRQ_PENDING, GFPIC_REG_IRQ_DISABLE_ALL, GFPIC_REG_IRQ_DISABLE, GFPIC_REG_IRQ_ENABLE, GF_PIC, GF_IRQ.

## Control Flow
Observed top-level routines include virt_init_IRQ, which suggests the file participates in boot or machine setup before handing control back to generic kernel code. Runtime paths revolve around gfpic_read, gfpic_write, virt_irq_enable, virt_irq_disable, virt_irq_startup, goldfish_pic_irq; those names indicate interrupt, MMU, console, or I/O handling once the platform is live. The platform path is declarative: parse boot metadata, register IRQ or platform devices, and expose resources to generic drivers.

## Dependencies
Direct includes: #include <linux/delay.h>, #include <linux/interrupt.h>, #include <linux/irq.h>, #include <linux/kernel.h>, #include <linux/sched.h>, #include <linux/sched/debug.h>, #include <linux/types.h>, #include <linux/ioport.h>, #include <asm/hwtest.h>, #include <asm/irq.h>, and 3 more. The file depends on architecture-local kernel contracts more than generic library code; changes here can ripple into boot, exception, or driver bring-up for the target architecture.

## Integration Points
Named functions visible from this file’s surface include gfpic_read, gfpic_write, virt_irq_enable, virt_irq_disable, virt_irq_startup, virt_nmi_handler, goldfish_pic_irq, virt_init_IRQ; those are the main touch points for the rest of the architecture code. The source integrates at the boundary between architecture-specific hooks and generic kernel subsystems such as MM, IRQ, timekeeping, platform devices, or firmware interfaces, depending on the file’s domain.

## Risks
Interrupt and timer paths are concurrency-sensitive; mistakes can deadlock the platform, lose interrupts, skew timekeeping, or create hard-to-reproduce edge cases under load.

## Test/Build Signals
There are no dedicated unit tests in the file. Practical validation is architecture-specific: successful compilation, clean link, and boot/runtime behavior on the relevant board or emulator path are the primary signals. Because this is board or architecture plumbing, regression detection usually comes from targeted boot logs, interrupt bring-up, console output, or MMU/driver smoke tests rather than generic kernel selftests.
