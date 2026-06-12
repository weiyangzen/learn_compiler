# Research: sources/linux/include/uapi/linux/usb/g_hid.h

## Purpose
This header defines small ioctl helpers for the USB HID gadget function.

## Important APIs/Data Structures
`MAX_REPORT_LENGTH` fixes the report buffer length used by `struct usb_hidg_report`, which carries a report number and payload. `GADGET_HID_READ_GET_REPORT_ID` reads the pending GET_REPORT ID, and `GADGET_HID_WRITE_GET_REPORT` writes a report response.

## Control Flow
When the host issues HID GET_REPORT, userspace can query the report ID and then supply the matching report data through the gadget HID ioctls.

## Dependencies
It relies on ioctl macros and fixed-width USB/UAPI types supplied by the include environment.

## Integration Points
It integrates HID gadget userspace programs with the kernel USB gadget HID function.

## Risks
Reports larger than `MAX_REPORT_LENGTH` do not fit this ABI. Callers must match report IDs with host requests and provide correctly sized report content.

## Test/Build Signals
Build signals include ioctl and structure visibility. Runtime signals include host GET_REPORT requests receiving expected data from the userspace gadget.
