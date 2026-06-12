# Research: sources/linux/drivers/media/platform/allegro-dvt/nal-h264.h

## Purpose
This header defines C representations of selected H.264 RBSP structures and helper mappings from V4L2 color/profile/level controls to H.264 syntax values. It is the interface for writing, reading, and printing H.264 SPS/PPS/filler NAL units.

## Important APIs/Data Structures
Important structures are `nal_h264_hrd_parameters`, `nal_h264_vui_parameters`, `nal_h264_sps`, and `nal_h264_pps`. Inline conversion APIs include `nal_h264_profile()`, `nal_h264_level()`, `nal_h264_full_range()`, `nal_h264_color_primaries()`, `nal_h264_transfer_characteristics()`, and `nal_h264_matrix_coeffs()`. External APIs include `nal_h264_write_sps()`, `nal_h264_read_sps()`, `nal_h264_print_sps()`, `nal_h264_write_pps()`, `nal_h264_read_pps()`, `nal_h264_print_pps()`, `nal_h264_write_filler()`, and `nal_h264_read_filler()`.

## Control Flow
Callers populate an SPS or PPS structure, often from V4L2 controls, then call the write function to emit a start-code-prefixed NAL unit. Read functions reverse the process into the same structures. Inline mapping helpers convert V4L2 enums before structure population.

## Dependencies
The header depends on kernel errno/types, V4L2 controls, and V4L2 colorspace/pixel definitions. Its implementation depends on `nal-rbsp.h`.

## Integration Points
`allegro-core.c` uses this header to generate H.264 SPS and PPS NAL units before encoded IDR/I data. The mapping helpers keep V4L2 user controls aligned with bitstream metadata written into SPS VUI and level/profile fields.

## Risks
Several arrays have fixed sizes such as HRD entries and POC-cycle offsets; callers and parsers must not accept syntax counts beyond those capacities. Unsupported V4L2 enum values map either to `-EINVAL` for profile/level or conservative defaults for color metadata, which can affect bitstream signaling.

## Test/Build Signals
Build signals include successful compilation of `nal-h264.c` and `allegro-core.c`. Runtime signals include valid SPS/PPS generation for H.264 capture format and successful filler insertion when Allegro core needs to pad non-VCL space.
