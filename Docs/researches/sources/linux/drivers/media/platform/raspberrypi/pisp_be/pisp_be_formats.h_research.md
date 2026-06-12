# Research: sources/linux/drivers/media/platform/raspberrypi/pisp_be/pisp_be_formats.h

## Purpose
This header defines the PiSP Backend driver's V4L2 image and metadata format table. It supplies pixel format, alignment, bit depth, plane sizing, number of planes, and colorspace policy used by `pisp_be.c`.

## Important APIs/data structures
`struct pisp_be_format` describes one format with `fourcc`, `align`, `bit_depth`, up to three fixed-point `plane_factor[]` values, `num_planes`, supported colorspace mask, and default colorspace. `PISPBE_MAX_PLANES` fixes the maximum plane count at three, while `P3()` encodes plane factors in eighths. `supported_formats[]` covers single-plane and multiplane YUV, RGB, Bayer, PiSP compressed Bayer, and greyscale formats. `meta_out_supported_formats[]` contains `V4L2_META_FMT_RPI_BE_CFG`.

## Control flow
The header has no executable control flow. `pisp_be.c` searches `supported_formats[]` by fourcc, uses the selected entry in try/set-format paths, derives bytesperline and sizeimage from `align`, `bit_depth`, and `plane_factor[]`, and uses the metadata table for the config node.

## Dependencies
It depends on `<linux/bits.h>` and `<linux/videodev2.h>` for bit helpers, V4L2 colorspace values, and fourcc definitions. It is coupled to Raspberry Pi PiSP compressed pixel formats and metadata formats exposed through kernel UAPI headers.

## Integration points
The table is the format contract between user-space V4L2 negotiation and PiSP BE hardware programming. Its colorspace masks allow JPEG, sRGB, SMPTE170M, and Rec.709 for RGB/YUV outputs, while raw/Bayer formats use RAW colorspace defaults.

## Risks
Incorrect plane factors or alignment directly produce wrong DMA offsets and buffer sizes. The use of single-plane formats with multiple hardware planes means `pisp_be.c` computes sub-plane addresses from this table, so mistakes can corrupt adjacent image data. Missing formats limit user-space pipelines; overly permissive colorspace masks can advertise combinations the ISP configuration does not actually generate.

## Test/build signals
Compilation of `pisp_be.c` validates table field names and fourcc availability. Runtime signals include correct `VIDIOC_ENUM_FMT`, try-format fallback to YUV420, expected bytesperline/sizeimage for single-plane and multiplane formats, RAW colorspace for Bayer/compressed formats, and `V4L2_META_FMT_RPI_BE_CFG` on the config node.
