# Research: sources/linux/drivers/iio/dummy/iio_simple_dummy.h

## Purpose
This header joins the main simple dummy driver with its optional event and buffer components. It defines the per-device state, scan element indexes, and feature-dependent function prototypes or stubs.

## Important APIs and Data Structures
`struct iio_dummy_state` stores cached DAC, ADC, differential, accelerometer, step, activity, calibration, lock, and optional event state. `enum iio_simple_dummy_scan_elements` assigns buffer scan indexes for voltage and acceleration channels. Conditional declarations expose event callbacks and registration helpers under `CONFIG_IIO_SIMPLE_DUMMY_EVENTS`; buffer setup/cleanup helpers under `CONFIG_IIO_SIMPLE_DUMMY_BUFFER`.

## Control Flow
There is no runtime flow in the header, but compile-time flow is important: when events or buffers are disabled, inline stubs let the main driver call the helpers unconditionally.

## Dependencies
The header depends on kernel types, mutex definitions from included kernel headers in consumers, and forward declarations for IIO and fake event structs. Optional implementations live in `iio_simple_dummy_events.c` and `iio_simple_dummy_buffer.c`.

## Integration Points
`iio_simple_dummy.c`, `iio_simple_dummy_buffer.c`, and `iio_simple_dummy_events.c` share this header. The scan indexes must match channel definitions in the main file and fake data ordering in the buffer file.

## Risks
Changing scan indexes or state fields can silently break buffer layout or event handling. Optional stub signatures must remain aligned with real implementations or configuration-specific builds will fail.

## Test/Build Signals
Compile all Kconfig combinations for `IIO_SIMPLE_DUMMY_EVENTS` and `IIO_SIMPLE_DUMMY_BUFFER`. Buffer tests should confirm scan index ordering, and event tests should confirm the optional fields are present only when event support is enabled.
