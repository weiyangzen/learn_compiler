# Research: sources/linux/drivers/media/i2c/tlv320aic23b.c

## Purpose

`tlv320aic23b.c` is a V4L2 I2C subdevice driver for the TI TLV320AIC23B audio codec. It initializes the codec for capture-oriented use, supports sample-rate selection through the V4L2 audio clock operation, and exposes an audio mute control.

## Important APIs and Data Structures

- `struct tlv320aic23b_state` stores the V4L2 subdev and one V4L2 control handler.
- `tlv320aic23b_write()` encodes a codec register and 9-bit value into the two-byte I2C write format and retries up to three times.
- `tlv320aic23b_s_clock_freq()` maps 32 kHz, 44.1 kHz, and 48 kHz requests to codec sample-rate register values.
- `tlv320aic23b_s_ctrl()` handles `V4L2_CID_AUDIO_MUTE`.
- V4L2 ops include `.log_status` and audio `.s_clock_freq`.

## Control Flow

Probe checks SMBus byte-data support, allocates state, initializes the V4L2 I2C subdev, resets the codec, disables DAC and microphone input, configures left-justified 24-bit master mode, sets input gain, selects 48 kHz, and activates the digital interface. It then creates the audio mute control, attaches the handler to the subdev, and applies defaults. Muting writes register 0 to mute both channels; unmuting writes register 0 again with a +3 dB gain setting. Remove unregisters the subdev and frees the control handler.

## Dependencies

The file depends on Linux I2C SMBus byte-data access and V4L2 subdev/control APIs. It includes core module, type, slab, ioctl, userspace access, I2C, videodev2, `media/v4l2-device.h`, and `media/v4l2-ctrls.h` headers.

## Integration Points

The I2C id is `"tlv320aic23b"`. Parent drivers can call the subdev audio `.s_clock_freq` operation and use the `V4L2_CID_AUDIO_MUTE` control. Status is available through V4L2 control logging.

## Risks

- `tlv320aic23b_write()` returns `-1` rather than a standard negative errno for invalid registers or final write failure.
- Only register 0 is used for mute/unmute, so both channels are treated together.
- Only three sample rates are supported.
- Initialization writes are not checked for failure in probe.
- The driver assumes a specific codec interface mode and does not expose controls for alternate serial formats.

## Test and Build Signals

Build signal is successful compilation with V4L2 controls. Runtime signals include probe log, successful reset/init sequence, accepted `s_clock_freq` calls for 32000/44100/48000, rejected unsupported sample rates with `-EINVAL`, and mute toggling without I2C error logs.
