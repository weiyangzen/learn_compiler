# Research: sources/linux/drivers/hid/usbhid/Kconfig

## Purpose
This Kconfig fragment defines USB HID transport support, optional PID force-feedback support, the legacy `/dev/hiddev` interface, and simple USB boot-protocol keyboard/mouse drivers.

## Important APIs/Data Structures
`USB_HID` is the main tristate USB HID transport layer, defaulting to `y` when USB and HID are available. `HID_PID` enables PID-compliant force feedback support. `USB_HIDDEV` enables the legacy raw `/dev/usb/hiddevX` interface and depends on `USB_HID`. `USB_KBD` and `USB_MOUSE` are expert-only boot protocol drivers that are shown when generic USB HID is not built in.

## Control Flow
There is no runtime control flow. Build-time selection determines whether `usbhid.o`, optional `hiddev.o`/`hid-pidff.o`, and boot-protocol drivers are compiled. The menu depends on USB, and a comment warns when input core support is missing for relevant paths.

## Dependencies
The main transport depends on `USB` and `HID`. Boot protocol drivers depend on `USB` and `INPUT`, and their menu is gated by `USB_HID!=y` and `EXPERT`.

## Integration Points
The symbols directly feed `usbhid/Makefile`. `USB_HID` builds `hid-core.c` as the transport used by USB HID interfaces; `USB_HIDDEV` and `HID_PID` add optional features to that module.

## Risks
Selecting boot-protocol keyboard or mouse instead of generic USB HID intentionally limits device functionality. `USB_HIDDEV` exposes a legacy raw interface that may have compatibility constraints. Dependency changes can break module composition in the Makefile.

## Test/Build Signals
Kconfig matrix testing should cover built-in and module builds for `USB_HID`, with and without `USB_HIDDEV` and `HID_PID`, plus expert boot-protocol configurations. Build output should include `usbhid`, `usbkbd`, and `usbmouse` according to selected symbols.
