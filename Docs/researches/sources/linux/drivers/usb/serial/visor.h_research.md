# Research: sources/linux/drivers/usb/serial/visor.h

## Purpose
`visor.h` defines vendor/product IDs and vendor-specific request structures for the Handspring Visor/Palm OS USB serial driver. It is the local protocol contract consumed by `visor.c`.

## Important APIs/data structures
The header defines USB vendor and product IDs for Handspring, Palm, Sony Clie, Acer, Samsung, Tapwave, Garmin, Aceeca, Kyocera, Fossil, and related devices. It also defines Visor request codes: `VISOR_REQUEST_BYTES_AVAILABLE`, `VISOR_CLOSE_NOTIFICATION`, `VISOR_GET_CONNECTION_INFORMATION`, and `PALM_GET_EXT_CONNECTION_INFORMATION`.

`struct visor_connection_info` contains a little-endian port count and up to two connection records with function ID and endpoint port number. `struct palm_ext_connection_info` contains extended Palm connection information, including endpoint-number layout and up to two extended connection records. Function and endpoint constants define generic, debugger, HotSync, console, remote file system, and endpoint identifiers.

## Control flow
The header has no executable control flow. It shapes the control-message parsing in `visor.c`: the driver sends the request codes over endpoint zero and interprets returned bytes using these structures and constants.

## Dependencies
The header depends on Linux integer typedefs such as `__le16`, `__u8`, `__u32`, and `__le32` being available from included kernel headers. It is guarded by `__LINUX_USB_SERIAL_VISOR_H` and is intended for inclusion by the Visor USB serial driver.

## Integration points
`visor.c` uses the ID constants to build USB device tables and uses the request/structure constants for Palm OS 3 and 4 enumeration, close notification, endpoint mapping, and logging of port functions. Any change here affects matching and protocol interpretation in the driver.

## Risks
The protocol structures support only two connections, matching the driver's stated maximum. Expanding device support beyond that would require coordinated changes in both the header and `visor.c`. Because these IDs are historical and sometimes reused, adding broad IDs can cause incorrect driver binding. The extended Palm structure includes fields whose meaning is partly documented as unknown or device-specific.

## Test/build signals
Build validation is compile-time: all constants and structures must remain compatible with `visor.c`. Runtime signals are indirect through Visor driver tests: correct device matching, correct connection-info request sizes, correct function logging, correct endpoint decisions, and successful close notification for supported Palm/Visor devices.
