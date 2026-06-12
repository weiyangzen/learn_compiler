# Research: sources/linux/drivers/leds/simatic/simatic-ipc-leds-gpio-elkhartlake.c

## Purpose
This file provides the Elkhart Lake GPIO lookup-table wrapper for Siemens SIMATIC IPC GPIO LEDs, especially BX-21A devices.

## Important APIs/Data Structures
It defines one `gpiod_lookup_table` named `simatic_ipc_led_gpio_table`, targeting controller `INTC1020:04` and LED indexes 0 through 5. A platform driver delegates to the shared GPIO core.

## Control Flow
Probe calls `simatic_ipc_leds_gpio_probe()` with the primary table and no extra table. Remove calls `simatic_ipc_leds_gpio_remove()` with the same primary table and NULL extra table.

## Dependencies
The module depends on the shared SIMATIC GPIO core, `leds-gpio`, SIMATIC IPC platform data, GPIO lookup-table APIs, and the Elkhart Lake pinctrl provider. The module soft dependency requests `simatic-ipc-leds-gpio-core` and `platform:elkhartlake-pinctrl`.

## Integration Points
The lookup table maps `leds-gpio` LED indexes to ACPI/GPIO controller pins 72, 77, 78, 58, 60, and 62, all active high. It integrates with the shared core's common six-LED naming.

## Risks
The hard-coded ACPI controller ID and pin numbers make this wrapper sensitive to firmware naming and board revisions. Because no extra table is passed, shared-core cleanup behavior must tolerate a NULL `table_extra`.

## Test/Build Signals
Build requires `CONFIG_LEDS_SIEMENS_SIMATIC_IPC_ELKHARTLAKE`. Runtime success is visible through driver binding to the platform device, `leds-gpio` registration, and active-high control of the six SIMATIC status LEDs.
