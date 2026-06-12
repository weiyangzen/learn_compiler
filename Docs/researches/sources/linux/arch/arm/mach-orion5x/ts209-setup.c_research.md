# Research: sources/linux/arch/arm/mach-orion5x/ts209-setup.c

## Purpose
Legacy board file for QNAP TS-109/TS-209. It installs NOR partitions, GPIO-backed PCI IRQ mapping, RTC/buttons/SATA settings, and board power-off support through the shared TSx09 helpers.

## Important APIs/Data Structures
Notable callable symbols: `ARRAY_SIZE`, `qnap_ts209_pci_preinit`, `irq_set_irq_type`, `gpio_free`, `orion5x_pci_map_irq`, `gpio_to_irq`, `qnap_ts209_pci_init`, `pci_common_init`.
Notable structs/types: `mtd_partition`, `physmap_flash_data`, `resource`, `platform_device`, `pci_dev`, `hw_pci`, `i2c_board_info`, `gpio_keys_button`.
Notable constants/macros: `QNAP_TS209_NOR_BOOT_BASE`, `QNAP_TS209_NOR_BOOT_SIZE`, `QNAP_TS209_PCI_SLOT0_OFFS`, `QNAP_TS209_PCI_SLOT0_IRQ_PIN`, `QNAP_TS209_PCI_SLOT1_IRQ_PIN`, `TS209_RTC_GPIO`, `QNAP_TS209_GPIO_KEY_MEDIA`, `QNAP_TS209_GPIO_KEY_RESET`.

## Control Flow
A `subsys_initcall` handles PCI host setup early, while the `MACHINE_START` init path performs common Orion bring-up, MPP selection, flash mapping, device registration, and TSx09-specific Ethernet/power-off wiring. `ts209` additionally initializes SATA and a second USB controller; `ts409` focuses on LED/button handling and leaves legacy PCI effectively unused.

## Dependencies
Direct include dependencies: `linux/gpio.h`, `linux/kernel.h`, `linux/init.h`, `linux/platform_device.h`, `linux/pci.h`, `linux/irq.h`, `linux/mtd/physmap.h`, `linux/mtd/rawnand.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `platform_device_register`, `i2c_register_board_info`, `register_platform_power_off`, `pci_common_init`, `MACHINE_START`, `subsys_initcall`, `orion5x_init`, `orion5x_pci_sys_setup`.

## Risks
Depends on many best-effort gpio requests; partial failures often only log errors and leave degraded board features.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); provides an ARM machine descriptor; hooks into early subsystem init.
