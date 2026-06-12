# Research: sources/linux/include/linux/hid-debug.h

## Purpose
This header declares HID debugfs helpers used to dump HID devices, reports, fields, usages, and live events when `CONFIG_DEBUG_FS` is enabled.

## Important APIs/Data Structures
The active API includes `hid_dump_input`, `hid_dump_report`, `hid_dump_device`, `hid_dump_field`, `hid_resolv_usage`, debug register/unregister/init/exit functions, and `hid_debug_event`. `struct hid_debug_list` stores a per-reader FIFO, async notification state, target HID device, list linkage, and read mutex.

## Control Flow
With debugfs enabled, HID core and drivers call the dump and event functions to populate debug files and event FIFOs. Without `CONFIG_DEBUG_FS`, all functions compile to no-op macros, so callers do not need their own conditionals.

## Dependencies
The enabled branch depends on `linux/kfifo.h` plus HID core types from surrounding includes. It also uses `seq_file`, `fasync_struct`, `list_head`, and `mutex` definitions from common kernel headers.

## Integration Points
It integrates with `struct hid_device` debugfs entries and HID event/report paths. The no-op fallback keeps HID drivers independent of debugfs configuration.

## Risks
Debug event paths must avoid blocking and must size FIFO writes against `HID_DEBUG_BUFSIZE`/`HID_DEBUG_FIFOSIZE`. The disabled macro for `hid_resolv_usage` expands to a void statement, so callers must only use it in contexts valid for the active implementation.

## Test/Build Signals
Build both with and without `CONFIG_DEBUG_FS`. Runtime signals include HID debugfs files appearing, report descriptor dumps being readable, and event streams not corrupting FIFO state under concurrent readers.
