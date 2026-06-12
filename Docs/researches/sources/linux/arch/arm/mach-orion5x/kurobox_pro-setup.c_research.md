# Research: sources/linux/arch/arm/mach-orion5x/kurobox_pro-setup.c

## Purpose
Legacy board file for Buffalo Kurobox Pro and Linkstation Pro/Live. It sets up NOR/NAND windows, board devices, optional PCI disable, and a microcontroller-driven power-off sequence carried over UART1.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_pci_map_irq`, `kurobox_pro_pci_init`, `orion5x_pci_disable`, `pci_common_init`, `subsys_initcall`, `kurobox_pro_miconread`, `udelay`, `readl`.
Notable structs/types: `mtd_partition`, `resource`, `orion_nand_data`, `platform_device`, `physmap_flash_data`, `pci_dev`, `hw_pci`, `mv643xx_eth_platform_data`.
Notable constants/macros: `KUROBOX_PRO_NOR_BOOT_BASE`, `KUROBOX_PRO_NOR_BOOT_SIZE`, `KUROBOX_PRO_NAND_BASE`, `KUROBOX_PRO_NAND_SIZE`, `UART1_REG`.

## Control Flow
The main machine init calls `orion5x_init()`, configures MPPs, registers flash and core peripherals, and installs a board-specific power-off function. That power-off path hijacks UART1, speaks a small checksum-protected protocol to an attached microcontroller, and requests watchdog kill/shutdown/poweroff commands in sequence.

## Dependencies
Direct include dependencies: `linux/gpio.h`, `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/pci.h`, `linux/irq.h`, `linux/delay.h`, `linux/mtd/physmap.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`, `i2c_register_board_info`, `register_platform_power_off`, `pci_common_init`, `MACHINE_START`, `subsys_initcall`, `orion5x_init`, `orion5x_pci_sys_setup`.

## Risks
Uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically; touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); provides an ARM machine descriptor; hooks into early subsystem init; contains explicit compile-time feature guards.
