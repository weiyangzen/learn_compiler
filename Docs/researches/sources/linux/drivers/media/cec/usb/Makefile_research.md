# Research: sources/linux/drivers/media/cec/usb/Makefile

## Purpose
This Makefile includes USB/serial HDMI CEC adapter driver subdirectories in the kernel build.

## Important APIs/Data Structures
It maps `CONFIG_USB_EXTRON_DA_HD_4K_PLUS_CEC`, `CONFIG_USB_PULSE8_CEC`, and `CONFIG_USB_RAINSHADOW_CEC` to the `extron-da-hd-4k-plus/`, `pulse8/`, and `rainshadow/` subdirectories.

## Control Flow
There is no runtime flow. Kbuild descends into each subdirectory when its configuration symbol is enabled.

## Dependencies
It depends on each child Kconfig symbol and subdirectory Makefile. The drivers themselves depend on serio and the CEC framework.

## Integration Points
It is the build aggregator for the listed USB/serio CEC drivers.

## Risks
Configuration or directory name drift would prevent a selected driver from being built.

## Test/Build Signals
With each config enabled, Kbuild should enter the matching subdirectory and build the child object.
