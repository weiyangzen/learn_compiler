# Research: sources/linux/drivers/media/radio/si470x/Makefile

## Purpose
This Makefile maps Si470x Kconfig symbols to the object files that implement common, USB, and I2C support.

## Important APIs/Data Structures
- `obj-$(CONFIG_RADIO_SI470X) += radio-si470x-common.o` builds shared V4L2/tuning logic.
- `obj-$(CONFIG_USB_SI470X) += radio-si470x-usb.o` builds USB HID transport support.
- `obj-$(CONFIG_I2C_SI470X) += radio-si470x-i2c.o` builds I2C transport support.

## Control Flow
There is no runtime control flow. The kernel build system evaluates the three configuration symbols and includes the matching object files in the module or built-in image.

## Dependencies
The Makefile relies on Kconfig enforcing `VIDEO_DEV`, `USB`, `I2C`, and common-driver dependencies. The transport objects depend on symbols exported by the common object.

## Integration Points
It binds the common implementation to optional bus-specific adapters. This lets one or both transports share the same exported `si470x_viddev_template`, `si470x_ctrl_ops`, `si470x_set_freq()`, `si470x_start()`, and `si470x_stop()`.

## Risks
If a transport is built without the common object due to Kconfig/build drift, link failures will occur. Conversely, common-only builds provide no hardware binding but still compile shared code.

## Test/Build Signals
Build tests should exercise `CONFIG_RADIO_SI470X=m/y`, `CONFIG_USB_SI470X=m/y`, and `CONFIG_I2C_SI470X=m/y`, including both modular and built-in combinations, to confirm object linkage and exported symbol resolution.
