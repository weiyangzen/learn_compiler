# Research: sources/linux/drivers/gpu/drm/exynos/regs-vp.h

## Purpose
`regs-vp.h` defines register offsets and bitfields for the Samsung Exynos video processor used with the HDMI mixer. It describes VP enable/reset/shadow update, mode, image size, luma/chroma addresses, source/destination geometry, scaling ratios, filter tables, and endian mode.

## Important APIs and Data Structures
- `VP_ENABLE`, `VP_SRESET`, `VP_SHADOW_UPDATE`, and `VP_MODE` control VP lifecycle and format mode.
- `VP_TOP_Y_PTR`, `VP_BOT_Y_PTR`, `VP_TOP_C_PTR`, and `VP_BOT_C_PTR` store luma/chroma addresses for progressive or interlaced fields.
- Geometry registers cover source/destination positions, sizes, and horizontal/vertical ratios.
- `VP_MASK()` and `VP_MASK_VAL()` pack bitfields such as image width/height and source horizontal position.

## Control Flow
There is no code flow in the header. `exynos_mixer.c` writes these registers when programming the VP plane and while resetting/enabling VP shadow updates.

## Dependencies
The header is paired with `regs-mixer.h` and consumed by mixer driver code on SoCs where the VP window is available. It relies on the driver to validate NV12/NV21 formats, tiled modifiers, and scaling ratios.

## Integration Points
The VP register set maps the Exynos mixer's third DRM plane to hardware video processing. It integrates YUV luma/chroma DMA, tiled/linear memory mode, interlaced line skipping, scaling ratios, and VP layer enable into the HDMI mixer pipeline.

## Risks
VP supports a narrow format set and has field-specific address requirements for interlaced modes. `VP_MODE_FMT_MASK` covers memory mode and format bits together, so careless writes can alter both. The reset loop in the driver depends on `VP_SRESET_PROCESSING` clearing in hardware.

## Test and Build Signals
Runtime coverage comes from mixer VP plane tests: NV12/NV21 linear and tiled buffers, interlaced output, scaling, field address programming, filter initialization, VP shadow update, and correct layer enable/disable.
