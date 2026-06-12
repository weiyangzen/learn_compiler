# Research: sources/linux/drivers/media/radio/si4713/radio-usb-si4713.c

## Purpose
This file implements support for the Silicon Labs Si4713 USB development board. It bridges USB HID-style control transfers into an emulated I2C adapter, creates a Si4713 V4L2 subdevice on that adapter, and exposes a V4L2 radio transmitter node.

## Important APIs/Data Structures
`struct si4713_usb_device` owns the USB device/interface, V4L2 device/video node, subdevice pointer, mutex, synthetic `i2c_adapter`, and a 64-byte command buffer. `start_seq` contains reverse-engineered startup commands. `command_table` maps Si4713 command IDs to USB framing metadata. V4L2 ioctl/file ops mirror the platform wrapper.

## Control Flow
USB probe validates the device ID, allocates state, runs the required startup command sequence, registers a `v4l2_device`, registers the emulated I2C adapter, creates the `si4713` subdevice with `v4l2_i2c_new_subdev_board`, then registers a TX radio node. I2C transfers are implemented by `si4713_transfer`: writes are translated to USB send commands and reads poll USB responses until CTS or timeout. Disconnect unregisters the video node, disconnects the V4L2 device, and releases the adapter through the V4L2 release callback.

## Dependencies
It depends on USB core, I2C core, V4L2 device/ioctl/control/event APIs, local `si4713.h`, and the Si4713 command/status protocol.

## Integration Points
The emulated adapter lets the common `si4713.c` driver run unchanged over USB. User-space integration is through the radio TX V4L2 node with modulator, frequency, and RDS controls.

## Risks
Startup and USB framing are reverse-engineered and order-sensitive. Timeouts are longer than the I2C path and incorrect CTS handling can make the common driver see spurious busy/error states. Cleanup must coordinate USB disconnect, V4L2 references, and adapter lifetime.

## Test/Build Signals
Build requires `CONFIG_USB_SI4713`. Runtime signals include USB ID match `10c4:8244`, successful startup sequence, I2C adapter registration, subdevice creation, and V4L2 device registration logs.
