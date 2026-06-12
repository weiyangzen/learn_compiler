# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-reg.h

## Purpose

`cx231xx-reg.h` is the register and bit-field map for the Conexant Cx23100/101/102 USB capture driver. It gives the rest of the cx231xx driver symbolic names for BT.656 SAV/EAV markers, host/chip control registers, analog front-end controls, video decoder/scaler/VBI registers, audio demodulator registers, transport-stream related fields, and final enumerated constants for video formats and output modes.

## Important APIs/Data Structures

This header contains no functions or structs; its public API is macro-only. The most visible groups are:

- SAV/EAV constants such as `SAV_ACTIVE_VIDEO_FIELD1`, `SAV_ACTIVE_VIDEO_FIELD2`, `SAV_VBI_FIELD1`, and `SAV_VBI_FIELD2`, which are consumed by the video and VBI parsers.
- Core chip and AFE register names such as `HOST_REG1`, `CHIP_CTRL`, `AFE_CTRL`, `DC_CTRL*`, `PIN_CTRL`, and `AUD_IO_CTRL`.
- Decoder/video block registers such as `MODE_CTRL`, `OUT_CTRL1`, `GEN_STAT`, `LUMA_CTRL`, `HSCALE_CTRL`, `VSCALE_CTRL`, `CHROMA_CTRL`, and `VBI_LINE_CTRL*`.
- VBI data and custom slicer fields such as `VBI_MISC_CFG*`, `VBI_PAY*`, and `VBI_CUST*_CFG*`.
- Audio/NICAM/MTS/source registers such as `DFT*_CTL`, `AM_MTS_DET`, `DPLL_CTRL*`, `NICAM_*`, `PATH*_CTL`, and `SRC*_CTL`.
- Value constants such as `VID_FMT_*`, `INPUT_MODE_*`, luma/chroma filter choices, `AUD_CHAN_SRC_*`, `OUT_MODE_*`, and `PHASE_INC_*`.

## Control Flow

There is no runtime control flow in this file. Control flow impact is indirect: code that parses streams branches on the SAV/EAV values, and hardware setup code writes register addresses and masks from this header through cx231xx I2C/control helpers.

## Dependencies

The file is standalone except for include guards. It is included by `cx231xx.h`, making the register constants transitively available to `cx231xx-video.c`, `cx231xx-vbi.c`, and other cx231xx sources.

## Integration Points

- `cx231xx-video.c` uses the active-video and blanking SAV/EAV constants while finding BT.656 boundaries and validating skipped lines.
- `cx231xx-vbi.c` uses `SAV_VBI_FIELD1` and `SAV_VBI_FIELD2` to decide which VBI field is being copied.
- V4L2 input status checks in `cx231xx-video.c` read `GEN_STAT` and test `FLD_VPRES` and `FLD_HLOCK`.
- The debug register ioctls in `cx231xx-video.c` expose selected internal, AFE, video, and I2S register spaces whose addresses are named here.

## Risks

- Register masks are untyped macros, so wrong register width, wrong I2C block, or mismatched endianness will not be caught by the compiler.
- Some fields share aliases or legacy names, which can make maintenance error-prone when different chip revisions use the same address differently.
- SAV/EAV constants are central to stream parsing; incorrect values would corrupt video/VBI buffer assembly rather than fail obviously.
- The header has no validation layer for reserved bits, so callers must preserve reserved fields manually when writing hardware registers.

## Test/Build Signals

- A compile build of the cx231xx driver validates that macro names used by implementation files still exist.
- Runtime smoke signals include successful V4L2 video/VBI registration and working stream capture, because stream parsing depends on this header's SAV/EAV values.
- Hardware-level regressions would appear as failed input status reporting, bad color/geometry/audio setup, failed tuner/decoder routing, or malformed VBI/video buffers.
