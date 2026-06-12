# Research: sources/linux/drivers/power/reset/piix4-poweroff.c

## Purpose
Implements Intel PIIX4-compatible ACPI poweroff for MIPS/PCI systems using PM I/O registers.

## Important APIs/Data Structures
Important globals are `pm_dev` and `io_offset`; `enum piix4_pm_io_reg` defines PM register offsets. Key functions are `piix4_poweroff`, `piix4_poweroff_probe`, `piix4_poweroff_remove`, and the `piix4_poweroff_driver` PCI driver.

## Control Flow
PCI probe enables and records the PM I/O BAR, stores the device, and installs the poweroff hook. `piix4_poweroff` writes ACPI sleep type/enable bits to PM control I/O registers. Remove clears ownership if the device being removed is active.

## Dependencies
Depends on PCI, I/O port access, PM definitions, delays, and global poweroff infrastructure.

## Integration Points
Selected by `POWER_RESET_PIIX4_POWEROFF`; it binds PCI PIIX4 power-management devices and exposes platform poweroff where firmware ACPI is not otherwise handling it.

## Risks
Global state supports only one PM device. I/O BAR decoding and sleep-type constants must match the chipset. The Kconfig depends on `HAS_IOPORT` because the driver uses port I/O.

## Test/Build Signals
Build with PCI, HAS_IOPORT, and MIPS or compile-test. Runtime tests should probe a matching PCI ID, verify PM I/O region use, and confirm ACPI S5 poweroff.
