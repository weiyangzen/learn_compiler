# Research: sources/linux/drivers/iio/common/ssp_sensors/ssp_iio_sensor.h

## Purpose
Defines reusable channel macros and sampling-frequency conversion helpers for SSP IIO sensor drivers.

## Important APIs/Data Structures
- `SSP_CHANNEL_AG()` creates signed 16-bit little-endian modified accelerometer/gyroscope-style channel specs with shared sampling-frequency info.
- `SSP_CHAN_TIMESTAMP()` creates the mixed timestamp channel used by SSP scans.
- `ssp_common_buffer_postenable()`, `ssp_common_buffer_postdisable()`, and `ssp_common_process_data()` are declared for child drivers.
- `ssp_convert_to_freq()` converts a millisecond polling interval to integer plus micro fractional frequency.
- `ssp_convert_to_time()` converts integer plus micro fractional frequency back to milliseconds.

## Control Flow
The macros expand at compile time into `iio_chan_spec` initializers. The conversion helpers guard zero values, then use `SSP_FACTOR_WITH_MS` to convert between period and frequency in IIO's integer-plus-micro representation.

## Dependencies
Depends on IIO channel definitions, bit macros, fixed integer types, and `div64_u64()` availability through included kernel headers in users of this header.

## Integration Points
Included by SSP child sensor implementations and the common SSP IIO helper. It provides the shared scan layout and sampling-frequency math expected by SSP sensor attributes.

## Risks
The conversion helpers use integer arithmetic and truncate where expected by IIO formatting; callers should not expect floating-point precision. The timestamp macro leaves endianness unspecified inside the scan type, matching the local mixed timestamp convention but requiring consumers to understand that layout.

## Test/Build Signals
Build signals are compile-time expansion of channel specs and successful type checking in SSP child drivers. Runtime signals are sampling-frequency sysfs values round-tripping consistently with millisecond delays.
