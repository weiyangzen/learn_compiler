# Research: sources/linux/include/linux/power/jz4740-battery.h

## Purpose
Defines platform data for the JZ4740 battery driver.

## Important APIs/data structures
`struct jz_battery_platform_data` contains `struct power_supply_info` battery metadata, a charger-state GPIO number, and polarity information through `gpio_charge_active_low`.

## Control flow
Platform setup passes static battery info and charger GPIO details to the driver, which reports battery/charging state through the power-supply class.

## Dependencies
References `struct power_supply_info`; users must include compatible power-supply definitions.

## Integration points
Used by JZ4740 platform battery code, GPIO charger-state detection, and power-supply reporting.

## Risks
Wrong GPIO or polarity inverts charger status. Static battery information must match the physical pack for useful user-space reporting.

## Test/build signals
Build the JZ4740 battery driver. Runtime checks should confirm GPIO charge-state transitions and exposed battery metadata.
