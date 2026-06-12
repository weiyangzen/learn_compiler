# Research: sources/linux/drivers/gpu/drm/i915/gvt/fb_decoder.c

## Purpose
`fb_decoder.c` decodes guest-programmed display plane registers into DRM-style framebuffer and cursor metadata for a vGPU. It translates virtual MMIO state into base GPA, dimensions, stride, tiling, bits per pixel, and DRM pixel formats.

## Important APIs and Data Structures
The exported APIs are `intel_vgpu_decode_primary_plane()` and `intel_vgpu_decode_cursor_plane()`. Internal `struct pixel_format` tables map Broadwell and Skylake plane format encodings to DRM fourcc values and bpp. `struct cursor_mode_format` maps cursor modes to size, bpp, and DRM format. Output is written into `struct intel_vgpu_primary_plane_format` and `struct intel_vgpu_cursor_plane_format` from `fb_decoder.h`.

## Control Flow
Both decode paths first choose the first enabled pipe with `get_active_pipe()`. Primary-plane decoding reads `DSPCNTR`, checks enable state, maps the hardware format using generation-specific helpers, validates the graphics memory base from `DSPSURF`, translates it with `intel_vgpu_gma_to_gpa()`, computes stride from `DSPSTRIDE`, reads width and height from `PIPESRC`, and extracts tile offsets from `DSPTILEOFF`.

Cursor decoding reads `CURCNTR`, maps the cursor mode, validates and translates `CURBASE`, extracts signed position fields from `CURPOS`, and reads cursor hot-spot values from pvinfo registers.

## Dependencies
The file depends on i915 display register headers, DRM fourcc definitions, `display_helpers.h`, `gvt.h`, `i915_pvinfo.h`, and GTT translation. It uses `GRAPHICS_VER()` to distinguish pre-Skylake and Skylake-plus format/stride encoding.

## Integration Points
The decoded plane structures are intended for display virtualization paths such as framebuffer sharing, dmabuf export, or vGPU display update notifications. They rely on `vgpu->gtt.ggtt_mm` being initialized and populated so that graphics memory addresses can be translated to guest physical addresses.

## Risks
Only the first active pipe is decoded, so multi-pipe display state is not represented by these APIs. Unsupported pixel formats, cursor modes, invalid GM addresses, or failed GMA-to-GPA translation return errors. Stride handling is generation-sensitive, especially for Y/YF tiling and unusual bpp combinations.

## Test and Build Signals
Build coverage requires all display register macros and DRM formats to be available. Runtime signals include successful primary and cursor decode for active guest modes, correct `base_gpa` translation, expected dimensions and stride for tiled and linear modes, and clean errors for disabled planes or unsupported formats.
