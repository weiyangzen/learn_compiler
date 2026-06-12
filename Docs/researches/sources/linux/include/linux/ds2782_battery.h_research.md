# Research: sources/linux/include/linux/ds2782_battery.h

## Purpose
This header defines platform data for DS278x battery monitor drivers.

## Important APIs/data structures
- `struct ds278x_platform_data` contains `rsns`, the sense resistor value or related platform-specific resistor parameter needed by the battery driver.

## Control flow
Board/platform code supplies `ds278x_platform_data` to the driver during device creation. The driver reads `rsns` to scale measurements. No runtime functions are declared in this header.

## Dependencies
The file is self-contained.

## Integration points
It integrates legacy platform-data based board descriptions with the DS278x battery driver.

## Risks
Incorrect `rsns` values will skew current/capacity calculations. The minimal structure has no versioning or range enforcement, so callers and driver must agree on units.

## Test/build signals
Build coverage comes from board files or drivers including the header. Runtime signals are plausible battery current/capacity readings after platform data is applied.
