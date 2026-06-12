# Research: sources/linux/drivers/input/touchscreen/tsc200x-core.h

## Purpose
This header is the private shared interface between the TSC2004/TSC2005 bus drivers and the common TSC200x core. It centralizes command/register bit definitions, default tuning values, exported common objects, and the common probe signature.

## Important APIs/Data Structures
- `TSC200X_CMD*` macros encode controller command bytes.
- `TSC200X_REG_*` macros define register selectors and regmap offsets.
- `TSC200X_CFR*` macros define default controller configuration register values and masks.
- Defaults such as `TSC200X_DEF_RESISTOR`, axis fuzz values, `MAX_12BIT`, `TSC2005_SPI_MAX_SPEED_HZ`, and `TSC200X_PENUP_TIME_MS` are shared by the core and bus wrappers.
- Extern declarations expose `tsc200x_regmap_config`, `tsc200x_pm_ops`, `tsc200x_groups`, and `tsc200x_probe()`.

## Control Flow
The header has no runtime control flow. It defines constants used by the core to program scanning and by the bus wrappers to build command bytes before calling `tsc200x_probe()`.

## Dependencies
It assumes Linux regmap, input, PM, and device-driver types are available through including C files. It is private to the touchscreen driver directory rather than a public UAPI.

## Integration Points
The header is the build-time contract between `tsc2004.c`, `tsc2005.c`, and `tsc200x-core.c`. The bus drivers provide transport-specific command callbacks matching the header's function pointer type.

## Risks
Register selector changes affect both I2C and SPI paths. The shared default configuration hard-codes sampling, averaging, resolution, and pen mode choices; device-specific deviations would need either new properties or wrapper changes.

## Test/Build Signals
Successful builds of both TSC2004 and TSC2005 confirm the header contract. Runtime confidence comes indirectly from core probe, scan start/stop, and pressure reporting working over both regmap transports.
