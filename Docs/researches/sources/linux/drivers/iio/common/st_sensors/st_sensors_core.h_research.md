# Research: sources/linux/drivers/iio/common/st_sensors/st_sensors_core.h

## Purpose
Provides a small private header for functions shared inside the ST common sensor implementation files.

## Important APIs/Data Structures
- Forward declares `struct iio_dev`.
- Declares `st_sensors_write_data_with_mask()` for internal users such as trigger setup.

## Control Flow
No runtime control flow exists in the header.

## Dependencies
Depends on integer type `u8` being available through includers and on IIO device typing.

## Integration Points
Included by `st_sensors_core.c` and `st_sensors_trigger.c` so trigger code can update sensor register bits without exposing extra local details.

## Risks
The header intentionally exposes only one helper. Adding more private declarations here would couple optional ST common objects more tightly.

## Test/Build Signals
Build validation is successful compilation of ST core and trigger objects that include this header.
