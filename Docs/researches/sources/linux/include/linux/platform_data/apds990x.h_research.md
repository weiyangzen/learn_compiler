# Research: sources/linux/include/linux/platform_data/apds990x.h

## Purpose
Defines platform tuning data for the APDS990x combined ambient-light and proximity sensor.

## Important APIs/Data Structures
IR LED current macros select drive levels. `struct apds990x_chip_factors` captures glass attenuation, clear/IR conversion coefficients, and device factor; values use `APDS_PARAM_SCALE` except `df`. `struct apds990x_platform_data` stores chip factors, proximity drive current, pulse count, and resource setup/release callbacks.

## Control Flow
The sensor driver reads tuning values during probe and calls setup/release callbacks around interrupt-line resource management.

## Dependencies
No includes are present; fields require integer and `u8` types from the including context.

## Integration Points
Connects board optical/mechanical properties and interrupt wiring to the APDS990x sensor driver.

## Risks
ALS/proximity results are highly dependent on correct glass attenuation, pulse count, and LED current. Callback failures can prevent interrupt-based operation.

## Test/Build Signals
Build the sensor driver with platform data. Runtime validation should compare lux/proximity readings against calibrated conditions and test interrupt setup and teardown.
