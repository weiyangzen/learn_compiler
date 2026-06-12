# Research: sources/linux/arch/mips/alchemy/board-gpr.c

## Purpose
This file provides Trapeze ITS GPR board support on Au1550. It sets board identity, reset and power-off behavior, UART availability, and registers the board's watchdog, flash, LEDs, I2C bus, and PCI host devices.

## Important APIs/Data Structures
Important entry points are `get_system_type()`, `prom_putchar()`, `board_setup()`, `gpr_pci_init()`, and `gpr_dev_init()`.
Key data structures are the `platform_device` instances for `adm6320-wdt`, `physmap-flash`, `leds-gpio`, `i2c-gpio`, and `alchemy-pci`; the `gpiod_lookup_table` used by the GPIO-backed I2C adapter; and the `mtd_partition` table for fixed flash layout.

## Control Flow
`board_setup()` runs during board setup and installs the reboot and power-off hooks, enables UART1/UART3, and deasserts UMTS-card reset via GPIO 215. `gpr_pci_init()` is an `arch_initcall`, intentionally early so PCI host registration happens before the generic MIPS PCI scan. `gpr_dev_init()` is a `device_initcall`; it installs the I2C GPIO lookup table, registers a board-level I2C device entry, and then bulk-registers the non-PCI platform devices.

## Dependencies
The file depends on Alchemy GPIO and UART helpers, the MTD physmap stack, LED GPIO support, the GPIO-backed I2C adapter, and the Alchemy PCI host driver.

## Integration Points
The PCI mapping callback feeds `alchemy-pci`. The lookup table names `alchemy-gpio2`, which must match the label exported by the Alchemy GPIO driver. `prom_putchar()` plugs into early boot output, and the flash partitions shape how generic MTD drivers expose storage to userspace.

## Risks
The implementation is highly board-specific and hard-codes GPIO numbers, memory ranges, and partition boundaries. Reset is implemented by pulsing a watchdog GPIO, so any electrical mismatch breaks reboot. `gpr_power_off()` is only a wait loop, meaning there is no real power-cut mechanism.

## Test/Build Signals
`CONFIG_MIPS_GPR` must build this file. The initcall ordering comment is a strong signal that PCI registration timing matters. At runtime, successful board bring-up should expose the named platform devices and the flash partitions listed in the file.
