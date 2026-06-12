# Research: sources/linux/drivers/usb/misc/appledisplay.c

## Purpose
Implements USB backlight control for Apple Cinema Displays. It registers a backlight device, uses HID class control reports to get/set brightness, and listens to interrupt reports from display brightness buttons.

## Important APIs/Data Structures
`struct appledisplay` stores the USB device, interrupt URB, backlight device, coherent URB buffer, control-message buffer, delayed work, button state, and sysfs mutex. Backlight callbacks are `appledisplay_bl_update_status()` and `appledisplay_bl_get_brightness()`. USB callbacks are `appledisplay_probe()`, `appledisplay_disconnect()`, and interrupt completion `appledisplay_complete()`.

## Control Flow
Probe matches Apple HID interfaces with known display product IDs, finds the first interrupt IN endpoint, allocates state, control buffer, URB, and coherent interrupt buffer, submits the interrupt URB, registers a uniquely named `appledisplay%d` backlight device, reads initial brightness, and stores interface data. Interrupt completion handles button up/down/none reports, schedules delayed work while a button is pressed, and resubmits the URB unless it is shutting down. Backlight get/set issue HID `GET_REPORT`/`SET_REPORT` control transfers for brightness under `sysfslock`. Disconnect kills the URB, cancels delayed work, unregisters the backlight, and frees buffers.

## Dependencies
Depends on USB interface drivers, HID request constants, backlight class support, delayed work, coherent USB buffers, atomic display numbering, mutexes, and known Apple VID/product IDs. Kconfig selects `BACKLIGHT_CLASS_DEVICE`.

## Integration Points
Userspace integrates through the backlight class sysfs interface. The display's physical buttons feed into the same brightness state by scheduling polling work after interrupt reports. The USB core binds by `appledisplay_table`, requiring Apple vendor, selected product IDs, HID interface class, and protocol 0.

## Risks
The driver assumes two-byte reports and brightness in byte 1. The work item polls while `button_pressed` remains set, so lost button-release reports could continue polling until a none report arrives. Error cleanup references `pdata->bd` carefully but must tolerate partial probe initialization. Control transfers serialize on `sysfslock`, but interrupt completion and delayed work interact with disconnect through URB kill and work cancellation.

## Test/Build Signals
Build signals include backlight and HID/USB API compatibility. Runtime signals include interrupt endpoint discovery, URB submission, `appledisplay%d` backlight creation, initial brightness read success, brightness set/get control-message return values, and clean disconnect logging.
