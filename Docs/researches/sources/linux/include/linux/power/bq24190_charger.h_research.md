# Research: sources/linux/include/linux/power/bq24190_charger.h

## Purpose
Provides platform data for the TI bq24190 charger driver.

## Important APIs/data structures
The single structure, `struct bq24190_platform_data`, contains a pointer to `const struct regulator_init_data` for initializing regulator support.

## Control flow
Platform or board code passes regulator initialization data to the bq24190 driver at probe time. The driver uses it when registering or configuring its regulator-facing functionality.

## Dependencies
The header includes `linux/regulator/machine.h` for regulator init data.

## Integration points
It connects platform data, the bq24190 charger driver, and the regulator framework.

## Risks
The header does not validate ownership or lifetime of `regulator_init_data`; platform code must ensure the pointed data remains valid for probe. Missing regulator data may limit features but should be handled by the driver.

## Test/build signals
Build bq24190 charger users with regulator support enabled. Probe tests should cover present and absent regulator init data and verify regulator registration constraints.
