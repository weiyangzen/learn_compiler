# Research: sources/linux/include/linux/power/bq25890_charger.h

## Purpose
Provides platform data for the TI bq25890 battery charger driver.

## Important APIs/data structures
`struct bq25890_platform_data` contains a pointer to `const struct regulator_init_data`. The header forward-declares the regulator init structure instead of including the regulator header.

## Control flow
Platform code attaches this data to the device, and the charger driver consumes it during probe when setting up regulator-facing behavior.

## Dependencies
The file depends only on the forward declaration of `struct regulator_init_data`, reducing include coupling.

## Integration points
It connects platform data users with the bq25890 charger driver and optional regulator framework registration.

## Risks
Because the regulator type is only forward-declared, users that allocate or initialize the pointed object must include the full regulator header themselves. Lifetime and null handling are delegated to the driver and platform code.

## Test/build signals
Build bq25890 platform-data users with and without regulator support. Probe tests should check null regulator data and valid regulator constraint propagation.
