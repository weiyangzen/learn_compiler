# Research: sources/linux/arch/arm/mach-orion5x/dns323-setup.c

## Purpose
Legacy board file for the D-Link DNS-323 family, including multiple hardware revisions. It detects revision at boot, chooses different MPP/LED/I2C/power-off behavior, optionally enables SATA, and registers flash/buttons/PHY quirks accordingly.

## Important APIs/Data Structures
Notable callable symbols: `dns323_pci_map_irq`, `orion5x_pci_map_irq`, `dns323_pci_init`, `pci_common_init`, `subsys_initcall`, `ARRAY_SIZE`, `dns323_parse_hex_nibble`, `dns323_parse_hex_byte`.
Notable structs/types: `pci_dev`, `hw_pci`, `mtd_partition`, `physmap_flash_data`, `resource`, `platform_device`, `mv643xx_eth_platform_data`, `gpio_led`.
Notable constants/macros: `DNS323_GPIO_LED_RIGHT_AMBER`, `DNS323_GPIO_LED_LEFT_AMBER`, `DNS323_GPIO_SYSTEM_UP`, `DNS323_GPIO_LED_POWER1`, `DNS323_GPIO_LED_POWER2`, `DNS323_GPIO_OVERTEMP`, `DNS323_GPIO_RTC`, `DNS323_GPIO_POWER_OFF`.

## Control Flow
Boot reaches `dns323_init()` through `MACHINE_START`. It first runs common Orion init, identifies board revision by SoC/PHY probing, chooses the matching MPP table, registers flash/LED/button/I2C resources for that revision, and then brings up Ethernet/I2C/UART/SATA plus the correct power-off and PHY-fixup logic. PCI init is split into a separate `subsys_initcall` and only used on rev A1.

## Dependencies
Direct include dependencies: `linux/gpio.h`, `linux/gpio/machine.h`, `linux/kernel.h`, `linux/init.h`, `linux/delay.h`, `linux/platform_device.h`, `linux/pci.h`, `linux/irq.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`, `i2c_register_board_info`, `register_platform_power_off`, `pci_common_init`, `MACHINE_START`, `subsys_initcall`, `orion5x_init`, `orion5x_pci_sys_setup`.

## Risks
Depends on many best-effort gpio requests; partial failures often only log errors and leave degraded board features; uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically; touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures; runtime board-revision detection uses direct phy probing and several revision-specific branches, increasing the chance of wrong-board heuristics.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); provides an ARM machine descriptor; hooks into early subsystem init; contains explicit compile-time feature guards.
