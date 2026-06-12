# Research: sources/linux/drivers/iio/dummy/iio_simple_dummy.c

## Purpose
This file implements the main IIO simple dummy software device. It is a reference driver showing IIO channel descriptions, direct-mode raw and processed attributes, calibration settings, software-device registration, and optional event/buffer integration.

## Important APIs and Data Structures
`iio_dummy_channels[]` describes single-ended voltage, differential voltage, acceleration, timestamp, DAC output, step counter, and activity channels. `struct iio_dummy_accel_calibscale` maps user-visible calibration scale values to pretend hardware register values. `struct iio_dummy_state` from the header stores all cached channel and optional event state. `iio_dummy_info` provides raw read/write callbacks and optional event callbacks.

## Control Flow
Probe allocates an `iio_sw_device`, allocates an `iio_dev`, initializes default cached values, sets name/channels/info/modes, registers optional event support, configures optional buffer support, and registers the IIO device. Reads use direct-mode claims for raw and processed live values, then return fixed offset/scale/sample-frequency values or locked calibration state. Writes update the DAC output, steps/activity values, accelerometer calibration, step enable, and height fields. Remove unregisters IIO, tears down buffer and event support, frees the name and device.

## Dependencies
The file depends on the IIO core, IIO sysfs/events/buffer helpers, IIO software-device registration, and optional functions declared in `iio_simple_dummy.h`. It uses mutex guards for cached state.

## Integration Points
The module registers an `iio_sw_device_type` named `dummy`, making instances available through the IIO software-device framework. Optional events are implemented by `iio_simple_dummy_events.c`; optional buffers by `iio_simple_dummy_buffer.c`; both are controlled by Kconfig and Makefile composition.

## Risks
This is intentionally fake hardware, so values are cached or constant and should not be mistaken for hardware behavior. Some writes clamp activity values but not every field has range validation. Direct-mode claims intentionally reject reads while buffered operation owns the device.

## Test/Build Signals
Build should pass with events and buffers disabled or enabled. Runtime checks include creating a software dummy device, reading all generated sysfs attributes, writing calibration and DAC values, validating `-EBUSY` during buffer ownership, and clean remove cleanup of optional subsystems.
