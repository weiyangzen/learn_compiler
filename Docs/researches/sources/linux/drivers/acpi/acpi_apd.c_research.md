# Research: sources/linux/drivers/acpi/acpi_apd.c

## Purpose
This file is the ACPI-to-platform-device bridge for a set of AMD and ARM64 ACPI platform devices. It supplements plain ACPI enumeration with fixed clocks, baked-in properties, and special setup hooks before creating platform devices.

## Important APIs/Data Structures
`struct apd_device_desc` describes per-HID behavior: `fixed_clk_rate`, optional property table, and a `setup()` callback. `struct apd_private_data` stores the allocated clock, ACPI device pointer, and descriptor. Main routines are `acpi_apd_setup()`, `fch_misc_setup()`, `acpi_apd_create_device()`, and `acpi_apd_init()`. `acpi_apd_device_ids[]` maps firmware IDs to descriptors via `driver_data`.

## Control Flow
`acpi_apd_init()` registers an ACPI scan handler. When a matching ACPI device is attached, `acpi_apd_create_device()` selects a descriptor from the match table. If no descriptor is provided, it delegates directly to `acpi_create_platform_device()`. Otherwise it allocates private data, runs the descriptor setup hook, stores the data in `adev->driver_data`, and finally creates the platform device with any built-in properties. Generic setup registers a fixed-rate clock and a clkdev alias. The AMD FCH misc path parses memory resources and `clk-name`, maps registers, and spawns a secondary `clk-fch` platform device.

## Dependencies
The file depends on core ACPI scan APIs, platform-device creation from `acpi_platform.c`, the common clock framework, optional AMD `clk-fch` platform data, and architecture-specific Kconfig guards.

## Integration Points
Its main integration point is ACPI scan attach. Downstream platform drivers see ordinary platform devices with ACPI fwnodes, augmented resources, device properties, and sometimes a registered input clock.

## Risks
Error unwinding around descriptor setup is manual. `adev->driver_data` is used as transient setup state before platform-device creation and must stay consistent with external detach/error paths. Fixed clock registration is unconditional on nonzero rates and does not appear to validate return values from `clk_register_fixed_rate()`.

## Test/Build Signals
This file is built into core ACPI via `acpi-y += acpi_apd.o`. Runtime validation comes from matching HIDs in `acpi_apd_device_ids[]`, successful platform-device creation, fixed-clock presence, and special-case device creation such as `clk-fch` for AMD FCH misc devices.
