# Research: sources/linux/drivers/hid/usbhid/Makefile

## Purpose
This Makefile defines how USB HID transport and related drivers are built.

## Important APIs/Data Structures
The composite `usbhid` module always includes `hid-core.o`, conditionally adds `hiddev.o` when `CONFIG_USB_HIDDEV` is enabled, and conditionally adds `hid-pidff.o` when `CONFIG_HID_PID` is enabled. Separate objects are selected for `usbkbd.o` and `usbmouse.o`.

## Control Flow
There is no runtime flow. Kbuild uses the `usbhid-y` and `usbhid-$(CONFIG_...)` lines to compose the module, and `obj-$(CONFIG_...)` lines to include modules or built-in objects.

## Dependencies
The file depends on the symbols declared in `usbhid/Kconfig`: `USB_HID`, `USB_HIDDEV`, `HID_PID`, `USB_KBD`, and `USB_MOUSE`.

## Integration Points
`hid-core.c` becomes the main USB HID transport module. Optional files extend it with HIDDEV and PID force feedback support. Boot-protocol keyboard and mouse drivers are separate Kbuild outputs.

## Risks
If optional source files or config symbols are renamed without updating this Makefile, module composition will fail. Since `hid-core.o` is always part of `usbhid`, build errors there block all generic USB HID support.

## Test/Build Signals
Build signals include successful `usbhid.o` generation with each optional combination, and correct independent builds for `usbkbd.o` and `usbmouse.o` under their boot-protocol symbols.
