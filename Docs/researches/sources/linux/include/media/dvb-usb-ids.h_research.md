# Research: sources/linux/include/media/dvb-usb-ids.h

## Purpose
This header centralizes USB vendor and product ID constants used by DVB USB drivers. It also provides small macros for building USB device ID table entries from the symbolic names.

## Important APIs/Data Structures
- `DVB_USB_DEV(pid, vid)` expands to a `USB_DEVICE()` table entry using `USB_VID_<pid>` and `USB_PID_<vid>`.
- `DVB_USB_DEV_VER(pid, vid, lo, hi)` expands to a version-bounded `USB_DEVICE_VER()` entry.
- `USB_VID_*` macros enumerate vendor IDs.
- `USB_PID_*` macros enumerate product IDs, including cold/warm firmware states and board revisions.

## Control Flow
There is no runtime logic in this header. Driver USB ID tables include this file and instantiate table entries with the macros or direct vendor/product constants. The USB core then matches devices against those tables during probe.

## Dependencies
The header includes `<linux/usb.h>` for `USB_DEVICE()` and `USB_DEVICE_VER()` initializers.

## Integration Points
It is shared by DVB USB library drivers and individual USB receiver drivers. Centralizing IDs avoids duplicated numeric constants and gives drivers consistent symbolic names for cold/warm firmware-loading variants.

## Risks
Device IDs are hardware ABI data; wrong constants cause missed probes or incorrect driver binding. Some product names share IDs or represent firmware re-enumeration states, so table entries must be chosen carefully. The macro parameter names are reversed conceptually: `DVB_USB_DEV(pid, vid)` concatenates the first argument with `USB_VID_` and the second with `USB_PID_`, so call sites must follow the macro's naming convention.

## Test/Build Signals
Build checks should compile all USB ID table users. Runtime validation includes plugging known devices, verifying cold-to-warm firmware re-enumeration, checking `modinfo` alias output, and confirming no unintended devices bind to a driver.
