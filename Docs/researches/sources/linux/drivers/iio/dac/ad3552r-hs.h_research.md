# Research: sources/linux/drivers/iio/dac/ad3552r-hs.h

## Purpose
Defines platform data and IO-mode types used by the AD3552R high-speed backend driver.

## Important APIs/Data Structures
- `enum ad3552r_io_mode` defines SPI, dual-SPI, and quad-SPI bus modes.
- `struct ad3552r_hs_platform_data` supplies backend register read/write callbacks, bus mode switching callback, and sample data clock rate.
- Forward declares `struct iio_backend`.

## Control Flow
There is no runtime control flow. The high-speed driver calls the callbacks supplied through this structure.

## Dependencies
Depends on the IIO backend type and fixed-width integer types provided by includers.

## Integration Points
Used by `ad3552r-hs.c` and by platform/backend glue code that instantiates the high-speed DAC platform device.

## Risks
All backend operations are function pointers; missing or incompatible callbacks make the high-speed driver unusable. The sample clock is trusted by the driver when reporting IIO sampling frequency.

## Test/Build Signals
Build validation is successful inclusion by the high-speed driver. Runtime validation is indirect through platform data presence and successful callback execution.
