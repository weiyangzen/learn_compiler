# Research: sources/linux/drivers/media/radio/si4713/radio-platform-si4713.c

## Purpose
This file implements the platform V4L2 radio wrapper for the Si4713 FM transmitter. It exposes a `/dev/radio*` transmitter node and forwards V4L2 operations to an already-created Si4713 I2C subdevice.

## Important APIs/Data Structures
`struct radio_si4713_device` holds a `v4l2_device`, `video_device`, and serialization mutex. The V4L2 file operations use `v4l2_fh_open`, `v4l2_fh_release`, `v4l2_ctrl_poll`, and `video_ioctl2`. The ioctl table supports querycap, get/set modulator, get/set frequency, control event subscription, status logging, and default subdevice ioctls.

## Control Flow
Probe requires platform data containing the I2C subdevice client. It allocates wrapper state, registers a `v4l2_device`, obtains the subdevice with `i2c_get_clientdata`, registers it under the V4L2 device, initializes a `video_device` from the template, wires the subdevice control handler, and registers a radio TX node. Remove unregisters the video and V4L2 devices.

## Dependencies
The file depends on platform device, I2C, V4L2 device/ioctl/control/event APIs, and the local `si4713.h` platform data contract.

## Integration Points
It integrates with `si4713.c`, which may instantiate the `radio-si4713` platform device after probing the I2C chip. User-space V4L2 calls are delegated to subdevice tuner/core operations.

## Risks
The wrapper assumes valid platform data and a valid subdevice client. Removal uses `platform_get_drvdata`, so correct V4L2 device driver data setup is critical for cleanup.

## Test/Build Signals
Build requires `CONFIG_PLATFORM_SI4713`. Runtime signals include "New device successfully probed", radio node creation, and successful V4L2 modulator/frequency calls forwarded to the subdevice.
