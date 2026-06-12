# Research: sources/linux/drivers/media/i2c/tvp514x.c

## Purpose

`tvp514x.c` is a V4L2 I2C subdevice driver for TI TVP5146/TVP5147 analog video decoders. It configures decoder registers, detects chip identity, routes analog inputs to output formatter modes, supports NTSC and PAL standards, exposes basic picture controls, and models the output as a media source pad with UYVY interlaced video.

## Important APIs and Data Structures

- `struct tvp514x_decoder` stores the V4L2 subdev, control handler, shadow register list, platform data, chip version, stream state, pixel format metadata, supported standards, current input/output routing, media pad, active bus format, and chip-specific init sequence.
- `struct tvp514x_std_info` maps each supported standard to dimensions, `REG_VIDEO_STD` value, and `struct v4l2_standard`.
- `tvp514x_reg_list_default` contains the default register program using `TOK_WRITE`, `TOK_SKIP`, and `TOK_TERM` tokens from `tvp514x_regs.h`.
- `tvp514x_write_regs()` executes tokenized register lists.
- V4L2 ops include `.s_std`, `.s_routing`, `.querystd`, `.s_stream`, pad mbus-code/format operations, and frame interval get/set.
- `tvp514x_ctrl_ops` handles brightness, contrast, saturation, hue, and autogain controls.

## Control Flow

Probe obtains platform data from legacy platform data or an OF endpoint, checks SMBus byte-data support, copies the default decoder template and register list, stores the matched init sequence, applies platform sync and clock polarities to shadow registers, initializes the V4L2 subdev, optional media entity, and controls, then registers the subdev asynchronously. Streaming enable writes the chip-specific power-on/init sequence, detects chip ID and ROM version, applies the current register configuration, and marks streaming active. Streaming disable writes power-down mode.

Standard query may temporarily power on the decoder, reads current or auto-detected video standard, checks lock bits based on selected CVBS or S-video input type, and reports unknown if no lock is present. Standard set writes `REG_VIDEO_STD` and updates the current standard. Routing writes `REG_INPUT_SEL` and output formatter bits, then updates cached state. Pad format operations accept only the current standard's UYVY 8-bit interlaced SMPTE170M format.

## Dependencies

The driver depends on Linux I2C SMBus byte-data access, V4L2 async subdev/control/fwnode/media APIs, OF graph parsing, `media/i2c/tvp514x.h` for platform definitions and input/output enums, and `tvp514x_regs.h` for register offsets, token definitions, status bits, and chip IDs.

## Integration Points

I2C ids and OF compatibles cover `tvp5146`, `tvp5146m2`, `tvp5147`, and `tvp5147m1`, each selecting an init sequence. The media controller path exposes one source pad as `MEDIA_ENT_F_ATV_DECODER`. Parent drivers use subdev video ops for input routing, standard selection/querying, and stream control, and use pad ops for bus format negotiation.

## Risks

- Only NTSC and PAL are supported even though the hardware has constants for more standards.
- `tvp514x_querystd()` starts streaming temporarily if needed but does not restore the prior powered-down state.
- Register cache indexing assumes register offsets align with entries in the default list for updated low addresses.
- OF endpoint parsing returns minimal platform data; absent endpoint/platform data prevents probe.
- I2C read/write retry loops retry on errors but return the last raw read/write result without richer diagnostics.
- Pad format support rejects any field, colorspace, code, width, or height mismatch.

## Test and Build Signals

Build should validate the local register header, `media/i2c/tvp514x.h`, OF matching, and V4L2 media-controller conditionals. Runtime signals include successful async subdev registration, chip ID detection on stream enable, picture controls updating registers, standard query reporting NTSC/PAL when lock bits are present, routing writes for supported inputs/outputs, and pad format enumeration returning `MEDIA_BUS_FMT_UYVY8_2X8`.
