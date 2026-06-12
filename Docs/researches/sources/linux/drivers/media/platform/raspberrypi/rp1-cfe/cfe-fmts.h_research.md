# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/cfe-fmts.h

## Purpose
This header defines the RP1 CFE format table used to translate between V4L2 pixel/meta formats, media-bus codes, CSI-2 data types, bit depths, remapped 16-bit formats, compressed PiSP formats, and FE-specific capabilities.

## Important APIs/data structures
The central data structure is the static `formats[]` array of `struct cfe_fmt`. Entries cover YUV, RGB, packed Bayer RAW8/10/12/14, 16-bit Bayer and greyscale FE outputs, PiSP compressed mode 1 formats, line-based embedded metadata, FE config metadata, and FE stats metadata. Flags mark metadata capture/output formats and formats usable on FE output pads.

## Control flow
The header only supplies data. `cfe.c` searches the table with `find_format_by_code()`, `find_format_by_pix()`, and `find_format_by_code_and_fourcc()`. `csi2.c` and `pisp-fe.c` use the same mappings to validate subdev pad formats and allowed remaps.

## Dependencies
It includes `cfe.h` and `<media/mipi-csi2.h>` for `struct cfe_fmt`, flags, media-bus codes, and CSI-2 data-type constants. It depends on V4L2 fourcc definitions for PiSP compressed and metadata formats.

## Integration points
The table is the shared contract across CSI-2 DMA programming, FE format validation, video-node format enumeration, and media-link validation. Remap entries allow a source bus format to be captured normally, expanded to 16-bit, or compressed by hardware where supported.

## Risks
An incorrect `csi_dt` programs the CSI-2 channel to listen for the wrong data type. Incorrect depth values break bytesperline and buffer-size calculations. Remap mistakes can advertise 16-bit or compressed capture modes that do not match the input media-bus code. Flags control whether formats appear on FE outputs or metadata nodes, so flag drift affects user-visible negotiation.

## Test/build signals
Compilation verifies the table constants. Runtime signals include correct `VIDIOC_ENUM_FMT` filtering by node type and media-bus code, successful link validation for matching source formats, correct CSI-2 datatype selection from frame descriptors, and valid buffer sizing for RAW, RGB/YUV, embedded metadata, FE config, and FE stats nodes.
