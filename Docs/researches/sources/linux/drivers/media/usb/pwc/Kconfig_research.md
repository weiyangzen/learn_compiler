# Research: sources/linux/drivers/media/usb/pwc/Kconfig

## Purpose
This Kconfig file exposes configuration switches for the Philips/OEM USB webcam driver.

## Important APIs/data structures
It defines `USB_PWC` as the main tristate driver option, `USB_PWC_DEBUG` as a verbose-debug option, and `USB_PWC_INPUT_EVDEV` as optional snapshot-button input-event support.

## Control flow
There is no runtime flow. Kconfig dependency resolution enables or disables compilation of the PWC driver and optional debug/input code paths.

## Dependencies
`USB_PWC` depends on `VIDEO_DEV` and selects `VIDEOBUF2_VMALLOC`. `USB_PWC_DEBUG` depends on `USB_PWC`. `USB_PWC_INPUT_EVDEV` defaults to enabled and depends on `USB_PWC` plus input subsystem availability through `USB_PWC=INPUT || INPUT=y`.

## Integration points
The symbols gate code in `pwc-if.c`, such as debug trace parameter handling and snapshot-button input device registration. The main symbol is consumed by the Makefile to build `pwc.o`.

## Risks
The unusual input dependency expression is important because the snapshot button requires input-core availability. Disabling `USB_PWC_INPUT_EVDEV` removes button reporting while leaving camera video support intact.

## Test/build signals
Build signals include `CONFIG_USB_PWC=m/y` producing the `pwc` module/built-in object, `CONFIG_USB_PWC_DEBUG` compiling debug trace support, and `CONFIG_USB_PWC_INPUT_EVDEV` compiling input-device registration paths.
