# Research: sources/linux/drivers/media/radio/radio-timb.c

## Purpose
`radio-timb.c` is a V4L2 platform driver for the Timberdale FPGA radio function. It acts mostly as a glue layer between a V4L2 radio node and two I2C subdevices: a tuner and a DSP.

## Important APIs/Data Structures
`struct timbradio` stores copied `timb_radio_platform_data`, tuner and DSP subdevice pointers, a `video_device`, `v4l2_device`, and mutex. V4L2 ioctls are thin wrappers that call tuner subdev operations for tuner and frequency get/set. The V4L2 control handler is taken from the DSP subdevice.

## Control Flow
Probe requires platform data, allocates managed state, initializes the video device and V4L2 device, creates tuner and DSP I2C subdevices on the configured adapter, assigns the DSP control handler, registers the radio node, and stores driver data. Remove unregisters the video device and V4L2 device.

## Dependencies
The file depends on platform-device APIs, V4L2 device/ioctl/control/event infrastructure, I2C subdevice creation, and `linux/platform_data/media/timb_radio.h`.

## Integration Points
It binds as `platform:timb-radio`. Platform data supplies the I2C adapter and board-info entries for tuner and DSP. Userspace sees one V4L2 radio device, while actual tuning and controls are delegated to subdevices.

## Risks
Missing or incorrect platform data fails probe. `i2c_get_adapter()` results are passed directly into subdev creation, so adapter lifetime/availability matters. The file assumes both tuner and DSP subdevices exist; partial creation results in device registration failure.

## Test/Build Signals
Build requires platform data headers, I2C, and V4L2. Runtime signs are platform probe success, both subdevices created, radio node registration, tuner ioctls forwarded correctly, DSP controls visible through V4L2, and clean removal.
