# Research: sources/linux/drivers/staging/media/imx/imx-media-utils.c

## Purpose

`imx-media-utils.c` provides shared format tables, format conversion, DMA-buffer helpers, media graph traversal helpers, video-device registration bookkeeping, subdevice naming, and pipeline stream start/stop for the i.MX media stack.

## Important APIs and Data Structures

The central data structure is the static `pixel_formats[]` table of `struct imx_media_pixfmt`, mapping V4L2 FourCC formats to media bus codes, bits per pixel, IPU color space, planar/Bayer/IPU-internal flags, and parallel-bus cycles.

Exported helpers include `imx_media_find_pixel_format()`, `imx_media_enum_pixel_formats()`, `imx_media_find_mbus_format()`, `imx_media_enum_mbus_formats()`, `imx_media_init_mbus_fmt()`, `imx_media_init_state()`, `imx_media_try_colorimetry()`, `imx_media_mbus_fmt_to_pix_fmt()`, DMA allocation/free helpers, `imx_media_grp_id_to_sd_name()`, `imx_media_add_video_device()`, `imx_media_pipeline_pad()`, `imx_media_pipeline_subdev()`, and `imx_media_pipeline_set_stream()`.

## Control Flow

Format lookup and enumeration scan `pixel_formats[]`, filter by selection flags and IPU-internal status, then match FourCC or media bus code. `imx_media_init_mbus_fmt()` fills a default or requested media bus format and colorimetry. `imx_media_try_colorimetry()` normalizes unsupported/default colorimetry and constrains YCbCr encoding to values supported by the Image Converter when routing through IC. `imx_media_mbus_fmt_to_pix_fmt()` maps media bus format to memory format, rounds width and stride to IPU burst/alignment requirements, and computes `sizeimage`.

DMA helpers allocate and free coherent buffers used for underrun or hardware programming paths. Graph traversal recursively follows enabled remote pads upstream or downstream to find a pad/subdevice/video node by group ID or buffer type. `imx_media_pipeline_set_stream()` locks the media graph, starts/stops the media pipeline object, calls the starting subdevice's `s_stream`, and unwinds the media pipeline on start failure.

## Dependencies

This file depends on V4L2 media-bus and pixel format definitions, media graph helpers, DMA coherent allocation, IPUv3 color-space definitions, and the structures declared in `imx-media.h`.

## Integration Points

All listed i.MX drivers use these helpers for format validation, default state initialization, colorimetry, capture/video stride calculation, pipeline traversal, and stream control. The capture node, CSI, VDIC, CSI-2, and CSC/scaler are especially coupled to the shared pixel-format table.

## Risks

Changing `pixel_formats[]` affects every subdevice and video node. Duplicate FourCC entries exist for IPU-internal and normal forms, so all lookups must pass the correct `PIXFMT_SEL_IPU` bit. `imx_media_mbus_fmt_to_pix_fmt()` rounds width up to 8 pixels and stride to 8 or 16 bytes, which can surprise userspace but is required for IDMAC. Recursive graph traversal does not detect cycles beyond normal media graph constraints.

The inspected subset output shows duplicated source lines in `imx_media_find_mbus_format()` and `imx_media_mbus_fmt_to_pix_fmt()`. If those duplicates are present exactly as shown, compilation may fail or at least deserves review.

## Test and Build Signals

Build signals include clean compilation of all exported helpers and no syntax errors around duplicated lines. Functional tests should enumerate formats, map every advertised media bus code back to a pixel format, validate stride/sizeimage for planar and packed formats, verify colorimetry defaults on IC and non-IC routes, allocate/free DMA buffers, traverse simple and branched media graphs, and confirm stream start failure unwinds media pipeline state.
