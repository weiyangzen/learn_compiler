# Research: sources/linux/include/linux/power/gpio-charger.h

## Purpose
Defines platform data for simple GPIO-backed charger devices exposed through the power-supply class.

## Important APIs/data structures
`struct gpio_charger_platform_data` contains the power-supply name, charger type, array of supplied battery names, and supplicant count.

## Control flow
Board data supplies this structure at probe; the GPIO charger driver reads GPIO state and registers a power-supply device using the provided metadata.

## Dependencies
Includes `linux/power_supply.h` and `linux/types.h`.

## Integration points
Connects board-level GPIO charger detection to power-supply consumers and battery devices via `supplied_to`.

## Risks
Incorrect charger type or supplied-to names can mislead charging policy. The header does not carry GPIO polarity; that must come from other platform or firmware data.

## Test/build signals
Build the GPIO charger driver. Runtime signals include correct online/offline state from GPIO changes and expected supplier links to batteries.
