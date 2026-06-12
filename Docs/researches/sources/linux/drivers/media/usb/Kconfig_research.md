# Research: sources/linux/drivers/media/usb/Kconfig

## Purpose
Defines the top-level Kconfig menu for USB media adapters and conditionally includes USB camera, analog TV, digital TV, hybrid TV, and SDR driver submenus.

## Important APIs/Data Structures
The main symbol is `MEDIA_USB_SUPPORT`, a boolean menuconfig shown when `USB && MEDIA_SUPPORT`. Nested conditions group `source` directives by capability: `MEDIA_CAMERA_SUPPORT`, `MEDIA_ANALOG_TV_SUPPORT`, `MEDIA_DIGITAL_TV_SUPPORT`, `I2C`, and `MEDIA_SDR_SUPPORT`.

## Control Flow
Kconfig evaluation first checks USB and media support, then exposes the "Media USB Adapters" menu. If enabled, it includes child Kconfig files under comments for webcams, analog TV, analog/digital TV, digital TV, webcam/TV shared devices, and SDR devices. The AirSpy Kconfig is sourced only under `MEDIA_SDR_SUPPORT`.

## Dependencies
Depends on the kernel Kconfig language and child files in `drivers/media/usb/*/Kconfig`. Digital TV USB submenus also require I2C support.

## Integration Points
This file controls visibility and inclusion of the USB media driver configuration tree. It pairs with `drivers/media/usb/Makefile`, where selected symbols map to directories and objects.

## Risks
Misplacing a `source` under the wrong capability hides drivers from valid configurations or exposes them when dependencies are absent. Comments are organizational only; the enclosing `if` guards are the real build constraints.

## Test/Build Signals
Kconfig tests should verify menu visibility for USB/media, camera-only, analog-only, digital-without-I2C, digital-with-I2C, and SDR configurations. AirSpy should appear only when SDR support is enabled.
