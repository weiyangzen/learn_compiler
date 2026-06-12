# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-std.h

## Purpose

`pvrusb2-std.h` declares helpers for converting between V4L2 video-standard bitmasks and readable pvrusb2 standard strings. These helpers support control symbols, logging, and default/available standard handling.

## Important APIs and Data Structures

The public functions are `pvr2_std_str_to_id`, `pvr2_std_id_to_str`, and `pvr2_std_get_usable`. They operate on `v4l2_std_id` masks and strings such as color-system plus modulation-system combinations.

No public struct types are declared.

## Control Flow

The parse flow converts strings of the documented form, such as color groups followed by modulation names separated by `/` and groups separated by `;`, into standard masks. The formatting flow walks a mask and emits a parseable string representation.

## Dependencies

The header depends on `linux/videodev2.h` for `v4l2_std_id` and V4L2 standard bits. The implementation depends on kernel string and allocation-related headers plus pvrusb2 tracing.

## Integration Points

`pvrusb2-hdw.c` uses these helpers to format EEPROM/default standard masks, build bit names for standard controls, parse user-provided standard control symbols, and determine the set of usable V4L2 standards.

## Risks

The string grammar is driver-specific and must remain consistent between parser and formatter. Invalid or unsupported color/modulation combinations are rejected. Callers must pass the correct buffer size because formatted output uses bounded kernel string operations but still returns consumed byte counts.

## Test and Build Signals

Good test signals include round-tripping formatted masks through the parser, rejection of malformed strings, correct coverage of PAL/NTSC/SECAM/ATSC bits, and correct interaction with hardware standard controls during initialization and sysfs/V4L control access.
