# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb-firmware.c

## Purpose
This file implements firmware download support for dvb-usb devices, especially Cypress AN2135/AN2235/FX2 controllers using Intel HEX-like firmware records. It also dispatches to device-specific firmware loaders when requested by a device property block.

## Important APIs/Data Structures
- `struct usb_cypress_controller` describes controller type, display name, and CPU control/status register address.
- `cypress[]` maps `DEVICE_SPECIFIC`, `CYPRESS_AN2135`, `CYPRESS_AN2235`, and `CYPRESS_FX2`.
- `usb_cypress_writemem` writes memory over USB vendor request `0xa0`.
- `usb_cypress_load_firmware` stops the CPU, writes firmware records parsed by `dvb_usb_get_hexline`, and restarts the CPU.
- `dvb_usb_download_firmware` requests firmware by name and dispatches to Cypress or device-specific loaders.
- `dvb_usb_get_hexline` parses one firmware record into `struct hexline`.

## Control Flow
During `dvb_usb_device_init`, cold devices call `dvb_usb_download_firmware`. The firmware file is requested from userspace/firmware storage. Cypress controllers are stopped by writing `1` to the CPU control register, firmware records are iterated and written to their target addresses, then the CPU is restarted by writing `0`. Device-specific controllers call the property-provided `download_firmware` callback instead. Firmware is released before returning.

## Dependencies
The file includes `dvb-usb-common.h` and `<linux/usb.h>`. It depends on Linux firmware loading, USB control messaging, controller type constants, `struct hexline` from the public dvb-usb header, and optional device-specific firmware callbacks.

## Integration Points
The init path calls `dvb_usb_download_firmware` for cold USB IDs. Device property tables provide `.firmware`, `.usb_ctrl`, and optionally `.download_firmware`. `usb_cypress_load_firmware` and `dvb_usb_get_hexline` are exported for reuse.

## Risks
Firmware parsing is minimal and assumes valid record layout; malformed files can return `-EINVAL`. The `cypress[type]` lookup assumes valid controller enum values. Transfer return values are compared to expected record length; partial writes abort. Device-specific mode requires a callback or returns `-EINVAL`. Firmware names in property tables must match installed firmware files.

## Test/Build Signals
Build should export `usb_cypress_load_firmware` and `dvb_usb_get_hexline`. Runtime signals include successful `request_firmware`, CPU stop/restart control writes, complete firmware record writes, expected USB re-enumeration or no-reconnect behavior, and clear error logs for missing firmware.
