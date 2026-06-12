# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_plane.c

## Purpose
This file implements the fsl-dcu primary plane: accepted formats, atomic validation, layer register programming, layer disable, plane reset on resume/init, and plane object allocation.

## Important APIs/Data Structures
The main helpers are `fsl_dcu_drm_plane_atomic_check()`, `fsl_dcu_drm_plane_atomic_update()`, `fsl_dcu_drm_plane_atomic_disable()`, `fsl_dcu_drm_init_planes()`, and `fsl_dcu_drm_primary_create_plane()`. `fsl_dcu_drm_plane_formats[]` lists RGB565, RGB888, XRGB/ARGB8888, XRGB/ARGB4444, XRGB/ARGB1555, and YUV422. The file uses `drm_gem_dma_object` to obtain the DMA address for descriptor register 3.

## Control Flow
Atomic check allows inactive plane states and rejects unsupported framebuffer formats. Atomic update maps the DRM format to DCU BPP and alpha-control fields, computes the DCU layer index as the inverse of the DRM plane index, fetches the backing GEM DMA address, then writes descriptor registers for size, position, base address, enable/format/alpha, chroma key defaults, tile, foreground, background, and LS1021A skip values. Disable clears `DCU_LAYER_EN`. Plane initialization zeros every descriptor register for every hardware layer.

## Dependencies
It depends on DRM atomic, plane, framebuffer, fourcc, GEM DMA, and local DCU register definitions. It uses regmap for hardware writes.

## Integration Points
`fsl_dcu_drm_primary_create_plane()` is consumed by CRTC creation. `fsl_dcu_drm_init_planes()` is called during resume from the main driver. The DCU layer register count and layer count come from `fsl_dcu_soc_data`.

## Risks
The update path uses `plane->state->fb` instead of `new_state->fb`, which relies on atomic helper state timing and is worth checking before refactors. Only plane format is validated; scaling, clipping, stride, rotation, and source coordinates are not deeply checked here. Layer index inversion makes plane ordering hardware-specific and can break if more planes are added.

## Test/Build Signals
Runtime validation should include modes with each accepted format, disable/enable cycles, resume after active scanout, and LS1021A versus VF610 layer register clearing. Build coverage requires DRM plane helper APIs and GEM DMA helpers.
