# Research: sources/linux/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_plane.c

## Purpose
`atmel_hlcdc_plane.c` implements DRM plane support for HLCDC/XLCDC layers: format mapping, scaling, rotation stride calculation, DMA descriptor management, CLUT/CSC programming, atomic update/disable, and layer IRQ diagnostics.

## Important APIs/Data Structures
`struct atmel_hlcdc_plane_state` extends `drm_plane_state` with source/destination geometry, discard area, AHB channel, bytes per plane, offsets, strides, plane count, and DMA descriptors. Exported objects include RGB/YUV format lists and ops tables `atmel_hlcdc_ops` and `atmel_xlcdc_ops`. Public functions include `atmel_hlcdc_create_planes()`, `atmel_hlcdc_plane_irq()`, `atmel_hlcdc_plane_prepare_disc_area()`, and `atmel_hlcdc_plane_prepare_ahb_routing()`.

## Control Flow
Atomic check validates scaling and visibility, computes offsets/strides for rotations, enforces layer capability limits, and stores derived state. Atomic update programs position, size, scaler, general settings, format, CLUT, DMA buffers, discard area, then enables/update-queues the layer. Reset/duplicate/destroy allocate and free DMA descriptors from a coherent pool.

## Dependencies
It depends on Linux DMA pools, HLCDC MFD registers, DRM atomic/blend/fourcc/framebuffer/GEM DMA helpers, and `atmel_hlcdc_dc.h`.

## Integration Points
CRTC atomic check calls discard and AHB preparation. DC IRQ code calls `atmel_hlcdc_plane_irq()`. SoC descriptors determine available registers and whether HLCDC or XLCDC ops are used.

## Risks
Rotation math uses signed strides and per-format subsampling; mistakes can DMA from wrong offsets. Scaling is rejected for alpha formats or layers lacking memory-size support. DMA descriptor lifetime is tied to plane state duplication/destruction.

## Test/Build Signals
Runtime signals include successful plane creation for all descriptor layers, correct rotated/scaled display, no DMA overruns, CLUT updates on gamma changes, and valid YUV CSC on high-end overlays.
