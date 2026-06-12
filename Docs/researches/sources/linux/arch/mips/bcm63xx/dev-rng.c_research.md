# Research: sources/linux/arch/mips/bcm63xx/dev-rng.c

## Purpose
Registers the BCM63xx hardware RNG block as a tiny platform device.

## Important APIs/Data Structures
- Key functions: `bcm63xx_rng_register()`
- Data structures/types: `struct resource`, `struct platform_device`

## Control Flow
The entire file is centered on `bcm63xx_rng_register()`, which runs as an `arch_initcall()` and publishes the resource-backed device.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/platform_device.h>`, `<bcm63xx_cpu.h>`
- Representative call dependencies: `bcm63xx_rng_register()` -> `BCMCPU_IS_6368()`, `bcm63xx_regset_address()`, `platform_device_register()`

## Integration Points
Lets the dedicated RNG driver probe without embedding BCM63xx register knowledge.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Boot signal: this file participates in init sequencing via `arch_initcall(bcm63xx_rng_register)`.
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
