# Research: sources/linux/drivers/mfd/menf21bmc.c

## Purpose
This file is the MFD core driver for the MEN 14F021P00 Board Management Controller. It verifies SMBus support, reads firmware revision fields, exits watchdog production mode if necessary, and registers watchdog, LED, and hardware-monitor child devices.

## Important APIs and Data Structures
`menf21bmc_cell[]` lists child MFD cells: `menf21bmc_wdt`, `menf21bmc_led`, and `menf21bmc_hwmon`. Command constants define revision and watchdog production-mode registers. `menf21bmc_wdt_exit_prod_mode()` performs the production-mode check and exit command. `menf21bmc_probe()` is the I2C driver probe entry.

## Control Flow
Probe checks that the adapter supports byte data, word data, and byte SMBus operations. It reads major, minor, and main firmware revision words, logs them, calls `menf21bmc_wdt_exit_prod_mode()` to ensure watchdog functionality is enabled, then calls `devm_mfd_add_devices()` to add all children. The production-mode helper reads `BMC_CMD_WDT_PROD_STAT`; if the value is `0x00`, it writes `BMC_CMD_WDT_EXIT_PROD`.

## Dependencies
The file depends on I2C SMBus support and the generic MFD core. Child functionality is delegated to separate drivers matching the registered cell names.

## Integration Points
The I2C driver binds to `"menf21bmc"`. Its children integrate into watchdog, LED, and hwmon subsystems through platform devices created by MFD core.

## Risks
Revision values are read as words and printed with decimal `%02d`, so formatting may not match firmware encoding if fields are BCD or endian-sensitive. Production-mode exit is unconditional for status `0x00`, making probe state-changing. There is no OF or ACPI match table in this file, only an I2C ID table.

## Test and Build Signals
Build with I2C and MFD core. Runtime signals include revision log output, no production-mode warning on normal hardware, successful child device registration, and functional watchdog child probing.
