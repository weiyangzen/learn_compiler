# Research: sources/linux/drivers/gpu/ipu-v3/ipu-cpmem.c

## Purpose
This file programs IPUv3 Channel Parameter Memory (CPMEM), the per-IDMAC-channel descriptor memory that describes frame size, stride, buffer addresses, pixel layout, planar offsets, burst sizes, rotation, alpha, and related DMA parameters.

## Important APIs/Data Structures
- `struct ipu_cpmem_word`, `struct ipu_ch_param`, and `struct ipu_cpmem` model the hardware parameter memory layout and private CPMEM state.
- `IPU_FIELD_*` macros encode bitfield word, offset, and size metadata consumed by `ipu_ch_param_write_field()` and `ipu_ch_param_read_field()`.
- Static `struct ipu_rgb` definitions describe RGB component offsets for supported DRM/V4L2 formats.
- Exported configuration APIs include `ipu_cpmem_zero()`, `ipu_cpmem_set_resolution()`, `ipu_cpmem_set_stride()`, `ipu_cpmem_set_buffer()`, `ipu_cpmem_set_uv_offset()`, `ipu_cpmem_interlaced_scan()`, `ipu_cpmem_set_axi_id()`, `ipu_cpmem_set_burstsize()`, `ipu_cpmem_set_block_mode()`, `ipu_cpmem_set_rotation()`, `ipu_cpmem_set_fmt()`, `ipu_cpmem_set_image()`, and `ipu_cpmem_dump()`.

## Control Flow
Initialization allocates `struct ipu_cpmem`, maps the CPMEM aperture, stores it in `ipu->cpmem_priv`, and initializes a lock. Most public setters translate logical image attributes into CPMEM bitfield writes. `ipu_cpmem_set_fmt()` maps DRM formats to IPU PFS/BPP/NPB fields or RGB component descriptions and enables separate alpha for `_A8` formats on supported channels. `ipu_cpmem_set_image()` accepts an `ipu_image`, programs resolution, stride, format, planar offsets, crop offsets, and both physical buffers.

Low-level field writes compute the target word and u32 index, mask and update fields that can cross a 32-bit boundary, and write MMIO values directly. `v4l2_pix_fmt_to_drm_fourcc()` bridges V4L2 pixel formats to the DRM-style format logic used internally.

## Dependencies
The file depends on Linux I/O, bit reversal, size definitions, DRM fourcc constants, V4L2 pixel formats, and IPUv3 private/public headers. It directly uses `ipu_idmac_read()`/`ipu_idmac_write()` for priority and separate-alpha registers.

## Integration Points
All IDMAC users depend on this file before enabling a channel. The image converter uses `ipu_cpmem_set_image()`, rotation, block mode, burst size, double-buffer-compatible buffer updates, and UV-offset updates per tile. Display/capture clients use it to describe memory-backed frames for DC/DP/IC/CSI paths. The PRG interaction is indirect: image-convert skips nonzero AXI IDs when `channel->ipu->prg_priv` is present because PRG snooping can collide with AXI ID programming.

## Risks
- CPMEM fields require 8-byte-aligned physical addresses and UV offsets; the code warns but still writes shifted values.
- Bitfield masks use `(1 << size) - 1`; field size assumptions must remain below 32 bits.
- V4L2 packed RGB interpretation is explicitly chosen to match GStreamer behavior, so format changes can affect userspace-visible color ordering.
- `ipu_cpmem_set_image()` treats unsupported formats as a warning path and still programs buffer addresses with offset 0 while returning `-EINVAL`.
- Separate-alpha setup only applies to a limited channel mapping and silently no-ops for unsupported channels.

## Test/Build Signals
Build coverage comes from `imx-ipu-v3.o`. Runtime validation includes correct CPMEM dumps, successful DMA without alignment warnings, correct colors for RGB/YUV formats, correct planar chroma offsets for cropped images, and successful rotated/interlaced paths using `ipu_cpmem_interlaced_scan()` and `ipu_cpmem_set_rotation()`.
