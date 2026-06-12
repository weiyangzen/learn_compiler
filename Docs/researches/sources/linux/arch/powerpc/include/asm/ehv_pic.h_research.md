# Research: sources/linux/arch/powerpc/include/asm/ehv_pic.h

## Purpose
Defines the private state and configuration bit meanings for the Freescale Embedded Hypervisor interrupt controller.

## Important APIs/data structures
`struct ehv_pic` contains the IRQ domain, `irq_chip`, and a core-interrupt flag. Constants define controller size (`NR_EHV_PIC_INTS`) and vector-priority polarity/sense bits. `ehv_pic_init()` and `ehv_pic_get_irq()` are the exported hooks.

## Control flow
Platform code initializes the controller through `ehv_pic_init()`, establishes IRQ remapping in `irqhost`, and later queries pending interrupts via `ehv_pic_get_irq()`.

## Dependencies
Depends on `linux/irq.h`.

## Integration points
Used by embedded hypervisor platform interrupt setup and the generic IRQ subsystem through `irq_domain` and `irq_chip`.

## Risks
The file is small but hardware-facing: wrong polarity or level/edge interpretation will produce broken interrupt delivery.

## Test/build signals
Build signals are successful interrupt-controller compilation. Runtime confidence comes from stable interrupt routing on eHV-backed systems.
