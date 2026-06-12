# Research: sources/linux/arch/mips/bcm63xx/dev-wdt.c

## Purpose
Registers the BCM63xx watchdog timer as a platform device.

## Important APIs/Data Structures
- Key functions: `bcm63xx_wdt_register()`
- Data structures/types: `struct resource`, `struct bcm7038_wdt_platform_data`, `struct platform_device`

## Control Flow
`bcm63xx_wdt_register()` runs as an `arch_initcall()` and publishes the watchdog resources.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/platform_device.h>`, `<linux/platform_data/bcm7038_wdt.h>`, `<bcm63xx_cpu.h>`
- Representative call dependencies: `bcm63xx_wdt_register()` -> `bcm63xx_regset_address()`, `platform_device_register()`

## Integration Points
Provides the attachment point for the BCM63xx watchdog driver.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `arch_initcall(bcm63xx_wdt_register)`.
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
