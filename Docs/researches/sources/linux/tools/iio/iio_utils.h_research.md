# Research: sources/linux/tools/iio/iio_utils.h

## Purpose

`iio_utils.h` declares shared data structures and helper APIs for the Industrial I/O sample tools.

## Important APIs and Data Structures

- `iio_dir` names the sysfs root, defaulting in the implementation to `/sys/bus/iio/devices/`.
- `struct iio_channel_info` captures channel name, generic type, scale, offset, scan index, storage size, bit layout, endian/sign flags, and scan location.
- Path format macros describe buffer scan-element and event directories.
- Helper declarations cover name parsing, parameter reading, channel-array construction/sorting, device lookup, and sysfs read/write operations.

## Control Flow

The header provides only declarations and inline suffix checking. Runtime behavior is implemented in `iio_utils.c` and consumed by the IIO tools.

## Dependencies

It depends on fixed-width integer types and C string functions for the inline suffix helper.

## Integration Points

`iio_event_monitor`, `iio_generic_buffer`, and `lsiio` share this API to find devices, parse sysfs attributes, and manipulate buffer/event configuration.

## Risks

`IIO_MAX_NAME_LENGTH` is an artificial cap used by callers for sysfs names. The suffix helper uses string lengths directly and assumes valid NUL-terminated strings.

## Test and Build Signals

Compile success across all IIO tools verifies the shared struct and prototypes. Runtime signals include correctly populated channel arrays, device lookup by name, and sysfs helper success codes.
