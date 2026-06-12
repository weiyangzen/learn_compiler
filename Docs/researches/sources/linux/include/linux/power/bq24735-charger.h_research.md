# Research: sources/linux/include/linux/power/bq24735-charger.h

## Purpose
Defines platform data for the TI bq24735 charger driver.

## Important APIs/data structures
`struct bq24735_platform` provides charge current, charge voltage, input current, power supply name, external-control flag, and `supplied_to`/`num_supplicants` relationships for the power supply class.

## Control flow
Board data supplies charger limits and naming at probe. If `ext_control` is set, the driver treats charger control as externally managed. Supplicant names are published to the power supply class.

## Dependencies
The header includes fixed-width types and `linux/power_supply.h`.

## Integration points
It bridges platform data, the bq24735 charger driver, power supply registration, and board-level charger control policy.

## Risks
Current and voltage units must match the driver expectation. `supplied_to` must remain consistent with `num_supplicants`, and `ext_control` can prevent software from managing charge state.

## Test/build signals
Build the charger driver with platform data. Runtime tests should verify configured charge/input limits, externally controlled mode, power supply naming, and supplicant links.
