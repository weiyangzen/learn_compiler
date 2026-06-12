# Research: sources/linux/drivers/platform/x86/intel/int3472/clk_and_regulator.c

## Purpose
This file registers INT3472-provided camera clocks and GPIO-backed regulators for sensor drivers.

## Important APIs/Data Structures
`img_clk_guid` identifies the ACPI DSM used for non-GPIO clock control. `skl_int3472_clock_ops` implements clock prepare/unprepare and rate reporting. `skl_int3472_register_regulator()` builds regulator descriptors and consumer supply maps, including optional second-sensor mapping.

## Control Flow
Clock enable toggles either a GPIO or an ACPI DSM call. Clock registration reads sensor `SSDB` MCLK speed, registers a clock, and creates a clkdev lookup for the sensor name. Regulator registration validates capacity and supply-name length, creates lower- and upper-case supply aliases, registers a GPIO-enabled regulator, and increments the regulator count. Cleanup drops clkdev/clock/GPIO and unregisters regulators.

## Dependencies
The file depends on ACPI DSM, common clock framework, clkdev, GPIO descriptors, regulator core, INT3472 platform data, and `SSDB` sensor buffer layout constants.

## Integration Points
`discrete.c` calls these helpers after decoding INT3472 GPIO resources. Sensor drivers then obtain clocks and regulators through normal clock/regulator consumer APIs.

## Risks
Clock prepare can sleep, so GPIO toggling is intentionally in `.prepare()` rather than `.enable()`. Supply-name aliases assume a fixed map count. Board-specific `second_sensor` mappings increase consumer map complexity. Missing `SSDB` MCLK data reports a 0 Hz clock rate.

## Test/Build Signals
Runtime signals include sensor drivers resolving clock and supply names and GPIO-backed regulators toggling with expected enable delays. Build signals include clean linkage with INT3472 platform-data structures and regulator/clock APIs.
