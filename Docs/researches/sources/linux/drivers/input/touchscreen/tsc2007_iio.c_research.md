# Research: sources/linux/drivers/input/touchscreen/tsc2007_iio.c

## Purpose
This file adds optional IIO direct-mode access to the TSC2007's ADC channels. It lets consumers read raw X, Y, Z1, Z2, auxiliary ADC, computed resistance, pen state, and temperature channels independently of the input event path.

## Important APIs/Data Structures
- `struct tsc2007_iio` stores a back pointer to the shared `struct tsc2007`.
- `tsc2007_iio_channel[]` defines nine indexed IIO channels with `IIO_CHAN_INFO_RAW`.
- `tsc2007_read_raw()` maps IIO channel numbers to TSC2007 transfer commands or derived resistance/pen values.
- `tsc2007_iio_configure()` allocates and registers the `iio_dev` with `INDIO_DIRECT_MODE`.

## Control Flow
The core driver calls `tsc2007_iio_configure()` after input registration. IIO reads acquire `tsc->mlock`, perform one or more `tsc2007_xfer()` calls, optionally calculate resistance, then send `PWRDOWN` so the controller is ready for normal touch IRQ operation again.

## Dependencies
This file depends on the IIO core, I2C-visible TSC2007 helpers from `tsc2007.h`, and the shared `mlock` convention. It is compiled only when `CONFIG_TOUCHSCREEN_TSC2007_IIO` is enabled.

## Integration Points
It exposes an IIO device named `tsc2007` attached to the I2C device. The input IRQ path and IIO path share the same hardware, so the mutex in `struct tsc2007` is the key integration point that prevents command interleaving.

## Risks
IIO reads can momentarily change the controller's ADC/power state, so the final `PWRDOWN` command is essential. The resistance channel reads only X, Z1, and Z2, not Y, because resistance formula #1 does not need Y. Errors from individual transfers are stored as integer values in some cases rather than fully propagated, matching the simple direct-read style.

## Test/Build Signals
Build with `CONFIG_TOUCHSCREEN_TSC2007_IIO=y` or `m` and verify an IIO device appears with channels `x`, `y`, `z1`, `z2`, `adc`, `rt`, `pen`, `temp0`, and `temp1`. Runtime checks should include simultaneous touch input and raw channel reads without stuck PENIRQ state.
