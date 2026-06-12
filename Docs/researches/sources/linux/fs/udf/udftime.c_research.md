# Research: sources/linux/fs/udf/udftime.c

## Purpose
`udftime.c` converts between UDF on-disk `struct timestamp` values and Linux `timespec64` values.

## Important APIs/Data Structures
- `udf_disk_stamp_to_time()` decodes UDF timestamp fields, timezone offset, and subsecond fields into `timespec64`.
- `udf_time_to_disk_stamp()` encodes a `timespec64` into UDF timestamp fields using the system timezone offset.
- `struct timestamp` comes from UDF descriptor definitions.

## Control Flow
Decode extracts type/timezone, applies a minute offset when the timestamp type is local time, treats the unspecified offset `-2047` as zero, converts calendar fields with `mktime64()`, and sanitizes bogus subsecond fields by zeroing nanoseconds.

Encode computes the current timezone offset from `sys_tz.tz_minuteswest`, adjusts seconds into local time, decomposes it with `time64_to_tm()`, and splits nanoseconds into centiseconds, hundreds of microseconds, and microseconds.

## Dependencies
This file depends on UDF descriptor definitions, Linux time conversion helpers, endian helpers, and global `sys_tz`.

## Integration Points
`super.c` uses these helpers for primary volume recording time and LVID finalization. Inode code elsewhere in UDF uses them when reading or writing UDF timestamps.

## Risks
Leap seconds are explicitly ignored. Encoding uses the global system timezone, so written timestamps depend on system configuration. Decode tolerates bogus subsecond fields but does not validate calendar ranges before `mktime64()`.

## Test/Build Signals
Tests should round-trip timestamps with positive, negative, and unspecified timezone offsets, validate nanosecond sanitization for invalid subsecond fields, and check LVID recording-time updates on sync/unmount. Build coverage comes from UDF time and descriptor APIs.

