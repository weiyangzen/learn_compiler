# Research: sources/linux/arch/arm/mach-orion5x/terastation_pro2-setup.c

## Purpose
Legacy board file for Buffalo Terastation Pro II/Live. It defines NOR flash, PCI interrupt wiring, RTC registration, and a UART1 microcontroller protocol used for orderly power-off.

## Important APIs/Data Structures
Notable callable symbols: `tsp2_pci_preinit`, `irq_set_irq_type`, `gpio_free`, `tsp2_pci_map_irq`, `orion5x_pci_map_irq`, `gpio_to_irq`, `tsp2_pci_init`, `pci_common_init`.
Notable structs/types: `physmap_flash_data`, `resource`, `platform_device`, `pci_dev`, `hw_pci`, `mv643xx_eth_platform_data`, `i2c_board_info`.
Notable constants/macros: `TSP2_NOR_BOOT_BASE`, `TSP2_NOR_BOOT_SIZE`, `TSP2_PCI_SLOT0_OFFS`, `TSP2_PCI_SLOT0_IRQ_PIN`, `TSP2_RTC_GPIO`, `UART1_REG`.

## Control Flow
The main machine init calls `orion5x_init()`, configures MPPs, registers flash and core peripherals, and installs a board-specific power-off function. That power-off path hijacks UART1, speaks a small checksum-protected protocol to an attached microcontroller, and requests watchdog kill/shutdown/poweroff commands in sequence.

## Dependencies
Direct include dependencies: `linux/gpio.h`, `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/pci.h`, `linux/irq.h`, `linux/delay.h`, `linux/mtd/physmap.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`, `i2c_register_board_info`, `register_platform_power_off`, `pci_common_init`, `MACHINE_START`, `subsys_initcall`, `orion5x_init`, `orion5x_pci_sys_setup`.

## Risks
Depends on many best-effort gpio requests; partial failures often only log errors and leave degraded board features; uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically; touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); provides an ARM machine descriptor; hooks into early subsystem init.
