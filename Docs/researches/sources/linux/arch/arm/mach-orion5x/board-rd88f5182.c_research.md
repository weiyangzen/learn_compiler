# Research: sources/linux/arch/arm/mach-orion5x/board-rd88f5182.c

## Purpose
Reference-design PCI glue for the Orion-NAS RD-88F5182 board. It prepares GPIO-backed PCI interrupt lines and maps slot INTx pins onto those GPIO IRQs before generic PCI enumeration runs.

## Important APIs/Data Structures
Notable callable symbols: `rd88f5182_pci_preinit`, `irq_set_irq_type`, `gpio_free`, `printk`, `orion5x_pci_map_irq`, `gpio_to_irq`, `rd88f5182_pci_init`, `pci_common_init`.
Notable structs/types: `pci_dev`, `hw_pci`.
Notable constants/macros: `RD88F5182_PCI_SLOT0_OFFS`, `RD88F5182_PCI_SLOT0_IRQ_A_PIN`, `RD88F5182_PCI_SLOT0_IRQ_B_PIN`.

## Control Flow
The file contributes only a `subsys_initcall`: `rd88f5182_pci_init()` checks the DT compatible, then runs `pci_common_init()` with GPIO-preinit and IRQ-map callbacks so the generic Orion PCI layer can enumerate the board.

## Dependencies
Direct include dependencies: `linux/gpio.h`, `linux/kernel.h`, `linux/init.h`, `linux/of.h`, `linux/platform_device.h`, `linux/pci.h`, `linux/irq.h`, `asm/mach-types.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `pci_common_init`, `subsys_initcall`, `orion5x_pci_sys_setup`, `orion5x_pci_sys_scan_bus`.

## Risks
Depends on many best-effort gpio requests; partial failures often only log errors and leave degraded board features.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); hooks into early subsystem init.
