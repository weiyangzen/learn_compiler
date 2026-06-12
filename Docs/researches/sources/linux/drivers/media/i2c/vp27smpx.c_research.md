# Research: sources/linux/drivers/media/i2c/vp27smpx.c

## Purpose
This file implements a small V4L2 I2C subdevice driver for the VP27SMPX audio processor. It tracks radio versus TV mode and programs audio multiplex mode for mono, stereo, and bilingual selections.

## Important APIs/Data Structures
- `struct vp27smpx_state` contains the `v4l2_subdev`, a `radio` flag, and the current `audmode`.
- `vp27smpx_set_audmode()` builds and sends the three-byte I2C command for the requested `V4L2_TUNER_MODE_*`.
- Subdev ops are split across core (`log_status`), tuner (`s_radio`, `s_tuner`, `g_tuner`), and video (`s_std`).

## Control Flow
Probe checks SMBus byte-data support, allocates state, initializes the V4L2 I2C subdev, defaults to stereo, and sends the initial audio mode command. `s_radio` marks radio mode, while `s_std` returns to TV mode. `s_tuner` only changes audio mode when not in radio mode; `g_tuner` reports TV-mode capabilities and the cached mode.

## Dependencies
- Linux I2C/SMBus byte-data support and V4L2 subdevice framework.
- V4L2 tuner mode constants and callers from bridge drivers that route tuner operations to this subdevice.

## Integration Points
- Used as an audio sidecar subdevice under an analog TV capture bridge.
- Host drivers call `s_std`, `s_radio`, `s_tuner`, and `g_tuner` through V4L2 subdev ops to keep audio mode aligned with TV/radio state.

## Risks
- There is no hardware readback; state is trusted after successful `i2c_master_send`.
- Radio mode suppresses audio-mode programming, so host driver ordering matters when switching between radio and TV.
- I2C write failure is logged but not returned to callers from `vp27smpx_set_audmode()`.

## Test/Build Signals
- Build with I2C and V4L2 subdev support.
- Probe should reject adapters without `I2C_FUNC_SMBUS_BYTE_DATA`.
- Functional testing should switch stereo/mono/language modes and TV/radio state while checking the expected I2C writes and `log_status` output.
