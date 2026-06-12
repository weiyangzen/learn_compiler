# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-tw28.c

## Purpose
This file detects and configures Techwell TW2815/TW2864/TW2865 video/audio decoder chips and programs an SAA7128 video encoder. It also provides per-channel video status, V4L2 picture control access, sharpness capability checks, and audio input gain access.

## Important APIs and Data Structures
The large `tbl_tw2864_*` and `tbl_tw2865_*` arrays are NTSC/PAL register templates. `tw2865_setup()`, `tw2864_setup()`, and `tw2815_setup()` adapt those templates for channel count, chip address, cascade mode, and audio routing.

`tw_readbyte()` and `tw_writebyte()` abstract register differences between TW286x and TW2815 chips. `tw_write_and_verify()` retries writes up to five times.

Public APIs include `solo_tw28_init()`, `tw28_get_video_status()`, `tw28_has_sharpness()`, `tw28_set_ctrl_val()`, `tw28_get_ctrl_val()`, `tw28_get_audio_gain()`, and `tw28_set_audio_gain()`.

## Control Flow
`solo_tw28_init()` probes each expected Techwell chip at `TW_BASE_ADDR + index`, classifies it by ID registers, verifies the detected count matches `nr_chans / 4`, programs SAA7128 for the current standard, then calls the chip-specific setup function for every detected chip.

TW286x setup copies the PAL or NTSC template, patches audio/link routing for 4/8/16-channel boards, skips read-only registers, and writes most registers with verification. TW2815 setup builds per-channel common registers, configures horizontal/vertical active windows, programs audio SFRs, and writes per-channel plus shared registers.

Control setters map V4L2 IDs to the correct chip register. Hue and brightness are offset for TW286x signed-register representation; saturation writes both U and V saturation on TW286x. Audio gain packs two channel gains per register nibble.

## Dependencies
The file depends on `solo_i2c_readbyte()` and `solo_i2c_writebyte()`, SOLO video-standard state, V4L2 control IDs, delay helpers, and Techwell register macros from `solo6x10-tw28.h`.

## Integration Points
Display and encoder V4L2 input enumeration call `tw28_get_video_status()`. Encoder controls call `tw28_set_ctrl_val()` and `tw28_get_ctrl_val()`. ALSA mixer controls call audio gain helpers. `solo_set_video_type()` re-runs `solo_tw28_init()` when switching PAL/NTSC.

## Risks
The setup code contains many board- and chip-specific magic values; regressions can be channel-count or chip-model specific. `tw_write_and_verify()` silently gives up after retries without returning an error. `solo_tw28_init()` only checks total detected count, not that the exact expected chip mix was found. The sharpness setter reads `TW286x_SHARPNESS(chip_num)` rather than the on-chip channel index, which is a point worth preserving or auditing carefully because the macro name suggests channel-based addressing.

## Test and Build Signals
Runtime signals include successful detection of `nr_chans / 4` Techwell chips, stable PAL/NTSC setup, correct V4L2 brightness/contrast/saturation/hue/sharpness behavior, video loss status matching real input state, and ALSA capture-gain changes affecting the correct camera channel. Build requires I2C, V4L2 IDs, and SOLO core definitions.
