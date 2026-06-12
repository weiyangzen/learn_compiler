# Research: sources/linux/drivers/media/usb/au0828/au0828-core.c

## Purpose
This file is the AU0828 USB driver core. It provides register control-message accessors, probe/disconnect, suspend/resume, media-controller device setup, source arbitration, and module registration.

## Important APIs/data structures
Important functions are `au0828_readreg()`, `au0828_writereg()`, `au0828_usb_probe()`, `au0828_usb_disconnect()`, `au0828_usb_release()`, `au0828_media_device_register()`, `au0828_enable_source()`, and `au0828_disable_source()`. Module parameters are `debug` and `disable_usb_speed_check`.

## Control flow
Probe accepts only interface 0, requires high-speed USB unless overridden, allocates `struct au0828_dev`, initializes locks and media/V4L2 state, powers the bridge, runs GPIO/I2C/card setup, registers analog, DVB, and RC features, then registers the media device graph. Disconnect marks the device disconnected, unregisters RC and DVB, clears `usbdev`, unregisters analog if present, and releases I2C/media/device memory.

## Dependencies
The file depends on USB core, media-controller APIs, V4L2 registration helpers, board setup, I2C registration, DVB registration, analog registration, and RC registration.

## Integration points
It is the module entry point through `usb_register()`/`usb_deregister()`. It coordinates all AU0828 submodules and installs media-device `enable_source`/`disable_source` callbacks used by V4L2, DVB, and audio entities.

## Risks
Media graph source ownership is subtle: tuner links can be shared by analog video, VBI, and audio, but not by DVB. Disconnect ordering must prevent polling or URB paths from touching a cleared USB device. Probe error unwinding calls disconnect for partial setup, so unregister functions must tolerate partially initialized state.

## Test/build signals
Runtime signals include successful high-speed probe, media device registration, source enable/disable logs, and clean suspend/resume. Build should be checked with media-controller enabled and optional analog/RC stubs disabled.
