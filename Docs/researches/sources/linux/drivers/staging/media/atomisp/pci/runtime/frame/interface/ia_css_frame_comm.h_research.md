# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/frame/interface/ia_css_frame_comm.h

## Purpose
This header defines the compact SP-visible frame and buffer structures used to communicate host frame metadata to firmware/SP code.

## Important APIs/data structures
Important structures include `ia_css_frame_sp_plane`, `ia_css_frame_sp_binary_plane`, `ia_css_frame_sp_yuv_planes`, `ia_css_frame_sp_nv_planes`, `ia_css_frame_sp_rgb_planes`, `ia_css_frame_sp_plane6`, `ia_css_sp_resolution`, `ia_css_frame_sp_info`, `ia_css_buffer_sp`, and `ia_css_frame_sp`. Conversion APIs are `ia_css_frame_info_to_frame_sp_info()` and `ia_css_resolution_to_sp_resolution()`.

## Control flow
Host-side `ia_css_frame_info` and `ia_css_resolution` are converted into narrower SP wire formats. The SP frame structure embeds a buffer source union and a plane union matching the frame format.

## Dependencies
The header depends on CSS type support, platform support, buffer queue communication enums, and `system_local.h` for `ia_css_ptr`.

## Integration points
`frame.c` implements the conversion functions. SP pipeline setup uses these structures when moving frame descriptors into SP-visible memory or queues.

## Risks
Fields are intentionally narrowed to `u16` and `unsigned char`, so oversized dimensions, formats, or bit depths can truncate if callers do not validate before conversion. The union layout must remain synchronized with SP firmware expectations.

## Test/build signals
Build should validate that queue buffer types and pointer types remain available. Tests should check conversion of boundary resolutions, padded widths, raw bit depth, and all plane-union variants used by supported formats.
