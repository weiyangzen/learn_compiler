# Research: sources/linux/include/linux/slimbus.h

## Purpose
This header defines the Linux SLIMbus client-driver interface, including device identity, driver registration, value/information element transfers, logical addressing, and stream lifecycle APIs used mostly by audio codecs and related bus devices.

## Important APIs/Data Structures
Key structures are `struct slim_eaddr`, `enum slim_device_status`, `struct slim_device`, `struct slim_driver`, `struct slim_val_inf`, and `struct slim_stream_config`. Important APIs include `slim_driver_register()`, `__slim_driver_register()`, `slim_driver_unregister()`, `module_slim_driver()`, `slim_get_devicedata()`, `slim_set_devicedata()`, `of_slim_get_device()`, `slim_get_device()`, `slim_get_logical_addr()`, `slim_xfer_msg()`, `slim_read*()`, `slim_write*()`, and stream calls from allocate through free.

## Control Flow
Client drivers register a `struct slim_driver`, bind through `probe()`, receive presence changes through `device_status()`, and use device data helpers for private state. Register/value access packages offsets, buffers, counts, and optional completions into `struct slim_val_inf` and sends a message class such as request/change/reply value or information. Audio paths allocate a `slim_stream_runtime`, prepare it with rate/bits/channel/port/direction configuration, enable it for active I/O, then disable, unprepare, and free it.

## Dependencies
It depends on the driver model (`struct device`, `struct device_driver`, `struct bus_type`), modules, completions, OF/device table matching, list heads, spinlocks, and ALSA-style stream direction constants supplied by callers.

## Integration Points
SLIMbus controller drivers expose `slimbus_bus` and create `struct slim_device` instances. Codec and audio drivers include this header to bind to devices, transfer value/information elements, and configure SLIMbus streams during PCM hardware-parameter and prepare phases.

## Risks
Logical address validity must be respected because devices may be absent or not yet enumerated. Message transfers are limited to small element sizes, and asynchronous completions must live long enough for request transactions. Stream channel and port counts must stay within the documented 256-channel and 32-port limits.

## Test/Build Signals
Build signals include SLIMbus controller/client drivers and OF matching. Runtime signals include successful probe/remove/status callbacks, logical-address assignment, register read/write success, and audio stream prepare/enable/disable/unprepare behavior on SLIMbus hardware or emulation.
