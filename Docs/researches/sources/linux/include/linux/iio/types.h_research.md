# Research: sources/linux/include/linux/iio/types.h

## Purpose
Defines shared IIO enums and value-format constants used across IIO core, drivers, events, and sysfs callbacks.

## Important APIs/Data Structures
`enum iio_event_info`, `enum iio_available_type`, `enum iio_chan_info_enum`, and `IIO_VAL_*` constants describe event attributes, available-list formats, channel attributes, and read/write return encodings.

Enums: `enum iio_event_info`, `enum iio_available_type`, `enum iio_chan_info_enum`.
Representative macros/constants: `_IIO_TYPES_H_`, `IIO_VAL_INT`, `IIO_VAL_INT_PLUS_MICRO`, `IIO_VAL_INT_PLUS_NANO`, `IIO_VAL_INT_PLUS_MICRO_DB`, `IIO_VAL_INT_MULTIPLE`, `IIO_VAL_INT_64`, `IIO_VAL_FRACTIONAL`, `IIO_VAL_FRACTIONAL_LOG2`, `IIO_VAL_CHAR`.

## Control Flow
Driver callbacks return `IIO_VAL_*` codes with integer fields; core code formats them for sysfs or parses writes based on the info enum and available type.

## Dependencies
- Direct includes: `uapi/linux/iio/types.h`.

## Integration Points
Included by IIO event, device, and driver headers as the shared vocabulary for channel data and attributes.

## Risks
Return-code/value mismatches create wrong sysfs formatting. Adding or reordering enums may affect switch statements and ABI names in core code.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
