# Research: sources/linux/drivers/iio/accel/mma9551_core.h

## Purpose
This header declares the shared MMA955xL helper API and constants used by the MMA9551 and MMA9553 IIO drivers. It defines application IDs, reset masks, a common autosuspend delay, GPIO pin enumeration, and a reusable accelerometer channel macro.

## Important APIs/Data Structures
Important constants include application IDs for version, GPIO, AFE, tilt, sleep/wake, pedometer, and reset/suspend/clear applications. `enum mma9551_gpio_pin` names GPIO6 through GPIO9. `MMA9551_ACCEL_CHANNEL(axis)` defines a raw acceleration channel with shared scale. Function prototypes cover config/status byte/word access, multiword access, masked config updates, GPIO configuration, version read, device/runtime PM state, sleep timing, shared acceleration read/scale, and app reset.

## Control Flow
There is no executable flow in the header. It provides declarations that downstream drivers call while holding their own mutexes, according to the locking contract documented in `mma9551_core.c`.

## Dependencies
The header depends on IIO channel macros and kernel bit macros being visible to including files. It also references `struct i2c_client` and `struct iio_chan_spec` types.

## Integration Points
`mma9551_core.c` implements this API. `mma9551.c` and `mma9553.c` include it and import the `IIO_MMA9551` namespace to link against the exported symbols.

## Risks
The reusable accelerometer channel macro bakes in raw and scale masks, so any future shared acceleration ABI changes affect both platform drivers. Header declarations do not enforce the caller-side locking requirement.

## Test/Build Signals
Build correctness is demonstrated when both MMA9551/MMA9553 drivers compile against these declarations and link to the namespace exports. The header has no standalone runtime test surface.
