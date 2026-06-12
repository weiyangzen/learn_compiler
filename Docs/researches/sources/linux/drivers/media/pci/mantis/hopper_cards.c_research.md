# Research: sources/linux/drivers/media/pci/mantis/hopper_cards.c

## Purpose
Implements the Hopper PCI bridge card driver entry points, PCI ID table, IRQ handler, probe/remove flow, and module registration for Hopper-based DVB cards.

## Important APIs/Data Structures
Defines module parameter `verbose`, `DRIVER_NAME`, interrupt labels, device count, `hopper_irq_handler`, PCI probe/remove routines, the PCI ID table, and the `pci_driver`. Uses `struct mantis_pci`, `struct mantis_ca`, `struct mantis_pci_drvdata`, and `struct mantis_hwconfig`.

## Control Flow
The IRQ handler reads interrupt status/mask, acknowledges GPIF and main interrupt bits, wakes CA HIF waiters, schedules CA event work, schedules UART work, queues DMA bottom-half work, and wakes I2C waiters. Probe allocates `mantis_pci`, binds hwconfig and IRQ handler, initializes PCI, HIF stream routing, I2C, MAC, DMA, and DVB in sequence. Failure labels unwind previously initialized layers. Remove tears DVB, DMA, I2C, and PCI down and frees state.

## Dependencies
Depends on PCI, IRQ, DVB core, Mantis common/PPCI/I2C/DMA/DVB/UART/IOC/register helpers, and `hopper_vp3028` hardware configuration.

## Integration Points
The driver registers with the PCI subsystem and plugs Hopper hardware config into common Mantis core operations. It is built into `hopper.o` by the local Makefile.

## Risks
IRQ work assumes `mantis->mantis_ca` is initialized before relevant IRQs fire. Probe unwind order must mirror initialization. Interrupt mask manipulation affects UART and HIF event delivery.

## Test/Build Signals
Build with `CONFIG_DVB_HOPPER`. Runtime signals include PCI probe, MAC read, DMA/DVB init, interrupt handling for DMA/I2C/CI/UART, and clean remove without workqueue use-after-free.
