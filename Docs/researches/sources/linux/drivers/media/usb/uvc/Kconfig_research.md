# Research: sources/linux/drivers/media/usb/uvc/Kconfig

## Purpose
This Kconfig fragment declares configuration options for the USB Video Class driver and its optional input-event support.

## Important APIs/data structures
`USB_VIDEO_CLASS` is a tristate option labeled `USB Video Class (UVC)`. It depends on `VIDEO_DEV` and selects `VIDEOBUF2_VMALLOC` and `UVC_COMMON`. `USB_VIDEO_CLASS_INPUT_EVDEV` is a boolean option for registering input devices for UVC button events, defaulting to enabled when dependencies are met.

## Control flow
There is no runtime control flow. At configuration time, enabling `USB_VIDEO_CLASS` allows the `uvcvideo` module or built-in driver to be built. Enabling `USB_VIDEO_CLASS_INPUT_EVDEV` compiles support for reporting device button events through the input subsystem when both UVC and input support are available.

## Dependencies
The fragment depends on the media V4L2 device layer through `VIDEO_DEV`, videobuf2 vmalloc memory support, common UVC helpers, and optionally the input subsystem for event reporting.

## Integration points
The selected symbols feed the UVC `Makefile`, which builds `uvcvideo.o` when `CONFIG_USB_VIDEO_CLASS` is enabled. The input-event option is consumed by other UVC source files in this driver directory, not by this Kconfig file directly.

## Risks
Misconfigured dependencies can hide the UVC driver or build it without required buffer infrastructure. The expression `USB_VIDEO_CLASS=INPUT || INPUT=y` is meant to keep input-event support link-safe for built-in versus module combinations.

## Test/build signals
Configuration tests should show `CONFIG_USB_VIDEO_CLASS=m` or `y` selecting vmalloc videobuf2 and UVC common support. With input enabled, `CONFIG_USB_VIDEO_CLASS_INPUT_EVDEV=y` should be visible only when the dependency expression is satisfied.
