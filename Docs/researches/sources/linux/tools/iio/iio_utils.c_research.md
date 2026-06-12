# Research: sources/linux/tools/iio/iio_utils.c

## Purpose

`iio_utils.c` implements shared sysfs and scan-element helpers for the Industrial I/O userspace tools.

## Important APIs and Data Structures

- `iio_dir` is the sysfs discovery root.
- `iioutils_break_up_name()` derives generic channel names by stripping direction prefixes and digits.
- `iioutils_get_type()` parses scan type strings such as endian/sign/bits/storage/shift into channel layout fields.
- `build_channel_array()` discovers enabled scan elements, reads index/scale/offset/type, and sorts by scan index.
- `find_type_by_name()` maps an IIO device or trigger name to its numeric sysfs instance.
- Sysfs helpers read/write integers, floats, and strings with optional verification.

## Control Flow

Channel discovery opens `bufferN`, counts `*_en` files set to 1, allocates an array, rereads enabled entries, fills per-channel metadata from companion `_index`, `_type`, scale, and offset files, then sorts the result. Sysfs write helpers construct `<basedir>/<filename>`, write the value, and optionally reopen the file to verify. Lookup scans `iio_dir` for matching type prefixes and compares each `name` file.

## Dependencies

The file depends on POSIX directory and stdio APIs, errno, dynamic allocation, and the sysfs layout exported by IIO devices and triggers.

## Integration Points

`iio_generic_buffer` uses channel arrays and sysfs writes for buffer capture. `iio_event_monitor` uses device lookup and event enable writes. `lsiio` uses read helpers and `iio_dir` for enumeration.

## Risks

Several filename constructions rely on sysfs naming conventions and fixed scan type formats. Verification reads strings with `%s`, so values containing whitespace are not supported. The channel count and second pass can race with concurrent sysfs changes.

## Test and Build Signals

Build success verifies shared helper declarations. Runtime signals include successful lookup by device/trigger name, populated enabled-channel lists, correct scale/offset conversion data, and negative errno returns for missing sysfs attributes.
