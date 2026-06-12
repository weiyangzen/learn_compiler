# Research: sources/linux/tools/iio/lsiio.c

## Purpose

`lsiio.c` lists Industrial I/O devices and triggers from sysfs, with optional channel listing.

## Important APIs and Data Structures

- `verblevel` controls default output versus sensor/channel detail.
- `type_device = "iio:device"` and `type_trigger = "trigger"` identify sysfs entries.
- `dump_one_device()` reads an IIO device `name` file and prints its numeric index.
- `dump_channels()` prints input raw/input channel files when verbosity is enabled.
- `dump_one_trigger()` reads and prints trigger names.

## Control Flow

`main()` parses repeated `-v`, validates no extra arguments, and calls `dump_devices()`. Enumeration opens `iio_dir`, first scans devices, optionally dumps channels, rewinds the directory, then scans triggers.

## Dependencies

The tool depends on `/sys/bus/iio/devices`, sysfs `name` files, POSIX directory APIs, and `read_sysfs_string()` from `iio_utils.c`.

## Integration Points

It is built by `tools/iio/Makefile` and helps users identify device/trigger names used by `iio_event_monitor` and `iio_generic_buffer`.

## Risks

Verbose channel dumping only recognizes files beginning with `in_` and ending in `_raw` or `_input`, so output channels or other attributes are omitted. Enumeration can race with device hotplug or driver unbinds.

## Test and Build Signals

A successful run prints `Device NNN: <name>` and `Trigger NNN: <name>` lines. `-v` should add indented channel attribute names under each device.
