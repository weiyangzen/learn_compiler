# Research: sources/linux/arch/mips/bcm47xx/serial.c

## Purpose
Registers BCM47xx UARTs as a `serial8250` platform device using either SSB or BCMA bus descriptors.

## Important APIs/Data Structures
- Key functions: `uart8250_init_ssb()`, `uart8250_init_bcma()`, `uart8250_init()`
- Data structures/types: `struct plat_serial8250_port`, `struct platform_device`, `struct ssb_mipscore`, `struct ssb_serial_port`, `struct bcma_drv_cc`, `struct bcma_serial_port`

## Control Flow
A `device_initcall()` reaches `uart8250_init()`, which switches on `bcm47xx_bus_type`, fills `plat_serial8250_port` entries from SSB or BCMA-discovered UART descriptors, and registers the shared platform device.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/serial.h>`, `<linux/serial_8250.h>`, `<linux/ssb/ssb.h>`, `<bcm47xx.h>`
- Representative call dependencies: `uart8250_init_ssb()` -> `memset()`, `ARRAY_SIZE()`, `platform_device_register()`; `uart8250_init_bcma()` -> `memset()`, `ARRAY_SIZE()`, `platform_device_register()`; `uart8250_init()` -> `uart8250_init_ssb()`, `uart8250_init_bcma()`

## Integration Points
Bridges BCM47xx bus discovery with the generic 8250 serial core.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `device_initcall(uart8250_init)`.
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
