# Research: sources/linux/include/linux/units.h

## Purpose
This header defines common unit-scaling constants and simple temperature conversion helpers for kernel code.

## Important APIs/Data Structures
It provides SI prefix divisors/multipliers, percentage scales (`PERCENT`, `PERMILLE`, `PERMYRIAD`, `PERCENTMILLE`), frequency, power, energy, bit/byte conversion constants, absolute zero in millicelsius, and helpers converting among Kelvin, deci-Kelvin, Celsius, and millicelsius.

## Control Flow
All conversions are inline arithmetic. Kelvin/Celsius helpers apply `ABSOLUTE_ZERO_MILLICELSIUS`; deci-Kelvin conversion uses `DIV_ROUND_CLOSEST`.

## Dependencies
It includes `linux/bits.h` for `BITS_PER_BYTE` and `linux/math.h` for rounding helpers.

## Integration Points
Thermal, power, hwmon, clock, networking, and measurement code use these constants to avoid repeated local scale definitions.

## Risks
Some names represent reciprocal scale denominators rather than multipliers, so callers must apply them correctly. Integer overflow is possible if large values are scaled before widening.

## Test/Build Signals
Signals include build coverage in thermal/power code and unit tests or driver tests that check exact temperature and rate conversions.
