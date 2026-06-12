# Research: sources/linux/drivers/media/i2c/vgxy61.c

## Purpose
This file implements the V4L2 subdevice driver for ST VG5661/VG5761 global-shutter sensors. It configures sensor variants, applies the required firmware patch, manages CSI-2 output, exposes HDR/gain/exposure controls, and starts or stops image streaming.

## Important APIs/Data Structures
- `struct vgxy61_dev` stores I2C/regmap handles, subdev/media pad, regulators, reset GPIO, clock data, CSI output configuration, mode tables, current format, runtime state, and V4L2 controls.
- `vgx661_mode_data` and `vgx761_mode_data` define per-sensor mode sizes, crops, and binning modes.
- Format descriptors map media bus codes to bits per pixel and CSI-2 data types.
- `vgxy61_ctrl_ops`, `vgxy61_subdev_ops`, `vgxy61_pad_ops`, and `vgxy61_video_ops` provide V4L2 control handling, pad format/selection enumeration, frame descriptors, and `.s_stream`.

## Control Flow
Probe allocates state, creates the CCI regmap, parses the CSI-2 endpoint into hardware lane/polarity fields, validates the input clock, reads optional strobe polarity, initializes the V4L2 subdev/entity, gets reset and regulator resources, powers the sensor, detects model and silicon revision, uploads and verifies the firmware patch, configures clocks/output, selects the variant mode table, initializes controls and media pads, enables runtime PM, and registers the subdev. Stream enable validates bandwidth, resumes runtime PM, writes format/ROI/binning registers, applies HDR, frame length, exposure, gain, flip, test pattern, and strobe settings, then requests streaming and waits for the streaming FSM. Stream disable sends a stop request, waits for standby, releases flip controls, and drops the PM reference.

## Dependencies
- Linux I2C, CCI regmap, regulator, GPIO, clock, runtime PM, and firmware-node endpoint parsing.
- V4L2 subdev, controls, events, media entity pads, and CSI-2 frame descriptor APIs.
- A valid device tree endpoint with 1, 2, or 4 CSI-2 data lanes and a 6-27 MHz sensor clock.

## Integration Points
- Registers as a `MEDIA_ENT_F_CAM_SENSOR` source subdevice with events and a single source pad.
- CSI receivers use the pad format and `vgxy61_get_frame_desc()` to infer pixel code, stream id, virtual channel, and CSI-2 datatype.
- The media graph relies on `v4l2_subdev_link_validate` from the entity ops.
- Sensor power state is tied to runtime PM and stream state, while controls update cached state before touching hardware when streaming.

## Risks
- Firmware patch upload and revision verification are mandatory; patch mismatch prevents probe.
- HDR mode, vblank, exposure limits, and strobe mode are tightly coupled; changing one path can invalidate sensor timing rules.
- Flip controls and strobe polarity have streaming restrictions, so concurrency around `.s_stream` and control writes must respect `sensor->lock`.
- CSI lane mapping is encoded into a compact register field; endpoint parsing mistakes can produce no image despite successful probe.

## Test/Build Signals
- Build with the driver and V4L2/media-controller support; endpoint parsing paths need firmware-node graph coverage.
- Probe tests should cover VG5661 and VG5761 IDs, cut2/cut3 support, bad NVM warnings, reset path, firmware patch verification, and clock range rejection.
- Runtime validation should stream each mode, change HDR/vblank/exposure/gain controls, verify bandwidth checks, and exercise suspend/resume.
