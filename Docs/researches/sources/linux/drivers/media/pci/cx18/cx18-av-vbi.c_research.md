# Research: sources/linux/drivers/media/pci/cx18/cx18-av-vbi.c

## Purpose
This file configures and decodes VBI data at the integrated A/V decoder. It supports raw VBI output, sliced VBI service-line programming, reading the active sliced configuration, and decoding ancillary data packets into V4L2 sliced VBI lines.

## Important APIs/Data Structures
`struct vbi_anc_data` models the VIP ancillary data payload. `decode_vps()` decodes VPS biphase data. Exported functions are `cx18_av_g_sliced_fmt()`, `cx18_av_s_raw_fmt()`, `cx18_av_s_sliced_fmt()`, and `cx18_av_decode_vbi_line()`. The static `sliced_vbi_did` array identifies first- and second-field ancillary data.

## Control Flow
Raw mode setup calls `cx18_av_std_setup()`, writes slicer delay, and configures output control for raw VBI. Sliced setup also calls standard setup, enables ancillary output, sanitizes impossible lines for PAL/NTSC, translates V4L2 services into decoder line-control nibbles, writes line-control registers, and updates VBI timing. Decode verifies the ancillary preamble/DID, maps SDID to a V4L2 service, applies slicer line offset, validates parity or VPS decoding, and returns the decoded payload pointer and line metadata.

## Dependencies
It depends on `cx18-driver.h`, decoder register helpers from the A/V core, V4L2 sliced VBI constants, `parity8()`, and `cx18_av_state` standard/timing fields.

## Integration Points
`cx18-ioctl.c` delegates raw and sliced VBI format ioctls to these subdevice operations. `cx18-fileops.c` and VBI processing code consume decoded sliced lines for user reads or MPEG private stream insertion.

## Risks
Line numbering is fragile because hardware reports slicer-relative lines and the driver applies `slicer_line_offset`. Incorrect PAL/NTSC field ranges or service mappings will drop valid services or expose invalid lines. Decode treats parity/VPS errors as empty lines.

## Test/Build Signals
Build validates V4L2 VBI constants and A/V helper prototypes. Runtime signals include successful `VIDIOC_G/S_FMT` for raw/sliced VBI, correct service lines for 50/60 Hz standards, and decoded caption/WSS/VPS/teletext packets without line shifts.
