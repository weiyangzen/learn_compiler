# Research: sources/linux/drivers/mfd/tqmx86.c

## Purpose
This platform MFD driver supports TQ-Systems x86 module PLD functions discovered through DMI. It maps LPC I/O registers, identifies the board, configures optional GPIO/I2C IRQ routing, and creates watchdog, GPIO, and optional soft I2C child devices.

## Important APIs/Data Structures
Module parameters `gpio_irq` and `i2c1_irq` select valid IRQs 7, 9, or 12. `tqmx86_board_id_to_name()` and `tqmx86_board_id_to_clk_rate()` translate board IDs. MFD cells are `tqmx86-wdt`, `tqmx86-gpio`, and optional `ocores-i2c` with `ocores_i2c_platform_data` and an EEPROM board-info entry.

## Control Flow
`tqmx86_init()` checks DMI matches and registers the platform driver. The DMI callback creates a `tqmx86` platform device. Probe maps the PLD I/O range, reads board ID/revision, checks the I2C detect register, configures GPIO IRQ routing if requested, sets the ocores clock rate, optionally configures and adds the soft I2C child, then adds watchdog and GPIO children.

## Dependencies
The file depends on DMI, platform devices, I/O port mapping, MFD core, ocores I2C platform data, module parameters, and x86 LPC-style I/O access.

## Integration Points
Child drivers bind to `tqmx86-wdt`, `tqmx86-gpio`, and `ocores-i2c`. DMI tables match TQ-Group/TQ-Systems products named `TQMx`. Module parameters let integrators route PLD external interrupts into Linux IRQ resources.

## Risks
IRQ resources are static globals mutated at probe time. Invalid IRQ module parameters produce errors but do not stop other children from being created. The I2C detect register is read with raw `inb()` outside the mapped range by design. Unknown boards default to a 24 MHz LPC clock with only a warning.

## Test/Build Signals
Runtime signals include DMI match, board identification log, child-device creation, optional ocores I2C child with EEPROM registration, and correct IRQ resource assignment when module parameters are supplied.
