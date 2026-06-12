# Research: sources/linux/drivers/input/touchscreen/hideep.c

## Purpose
`hideep.c` is an I2C/regmap driver for HiDeep touchscreen controllers. It supports multitouch, optional capacitive keys, power/reset management, native-protocol forcing, sysfs firmware metadata, and a firmware-update path through program/NVM mode.

## Important APIs/Data Structures
`struct hideep_ts` contains the client, input device, regmap, regulators, reset GPIO, mutex, event/program transfer buffer, key map, DWZ metadata, firmware size, and NVM mask. Important data formats are `struct hideep_event`, `struct dwz_info`, and `struct pgm_packet`. Key functions include `hideep_probe()`, `hideep_irq()`, `hideep_parse_and_report()`, `hideep_load_dwz()`, `hideep_update_fw()`, and program-mode helpers for NVM read/write/verify.

## Control Flow
Probe checks I2C and IRQ, initializes regmap and power resources, powers on, loads DWZ info by entering program mode, optionally forces native protocol, registers input, and requests a threaded IRQ. IRQ bulk-reads the event block at `HIDEEP_EVENT_ADDR`, parses touch count, key count, and low-power count, reports MT slots and configured keycodes, then syncs. Firmware update is triggered by sysfs, requests a product-specific firmware file, disables IRQ under mutex, enters program mode, writes changed pages, verifies NVM, resets, and reloads DWZ.

## Dependencies
The driver uses I2C, regmap with 16-bit little-endian registers/values, firmware loader, GPIO, regulators, input multitouch, touchscreen properties, ACPI/OF matching, sysfs attributes, mutex guards, and IRQ disable guards.

## Integration Points
It registers an I2C driver named `hideep_ts`, exposes sysfs attributes `version`, `product_id`, and `update_fw`, supports ACPI ID `HIDP0001` and OF compatible `hideep,hideep-ts`, and accepts `linux,keycodes` plus `hideep,force-native-protocol` properties.

## Risks
The firmware flasher is complex and touches NVM protection, erase, write, and verify sequences. Incorrect product-code detection affects firmware size and mask. Event reads assume a fixed 108-byte layout and key indices supplied by firmware. Power sequencing and reset mode differ depending on reset GPIO availability.

## Test/Build Signals
`module_i2c_driver()`, ACPI/OF/I2C device tables, and sysfs group registration are build signals. Runtime logs cover DWZ load failures, firmware update/verify errors, missing IRQ, regmap failures, and event-read failures.
