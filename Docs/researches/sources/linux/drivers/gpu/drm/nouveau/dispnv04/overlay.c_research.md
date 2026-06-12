# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/overlay.c

## Purpose
This file implements legacy nouveau DRM overlay planes for NV04 and NV10-NV40 chipsets. It creates DRM overlay planes, validates scaling constraints, pins framebuffer BOs in VRAM, programs PVIDEO registers, and exposes color-key and video adjustment properties.

## Important APIs/Data Structures
- `struct nouveau_plane` wraps `struct drm_plane`, current pinned BO, flip state, properties, color encoding, and a hardware parameter callback.
- `formats[]` lists supported YUV formats: YUYV, UYVY, NV12, and NV21, with older chipsets restricted to packed formats.
- `nv10_update_plane()` and `nv10_disable_plane()` program NV10-style PVIDEO buffers.
- `nv04_update_plane()` and `nv04_disable_plane()` program the older NV04 overlay path.
- `nouveau_overlay_init()` selects the NV04 or NV10 implementation based on chipset.

## Control Flow
Plane updates convert 16.16 source rectangles to integer pixels, validate scaling and source offsets, pin the framebuffer BO, program register state, and unpin the previously active BO. NV10 uses alternating PVIDEO buffers via `flip`; NV04 writes both buffer descriptors and toggles `NV_PVIDEO_SU_STATE`. Property changes update stored values and immediately reprogram color-key, luminance, chrominance, or format flags when possible.

## Dependencies
The file depends on DRM plane, framebuffer, and FourCC APIs; nouveau BO/GEM helpers; `nvif` MMIO helpers; display and connector headers; and `nvreg.h` for PVIDEO/PCRTC register constants.

## Integration Points
`nouveau_overlay_init()` is called by legacy display initialization to create overlay planes. The planes integrate with DRM universal planes, color encoding properties, and framebuffer BO pinning in VRAM. NV10 overlays also coordinate with CRTC engine selection through `NV_PCRTC_ENGINE_CTRL`.

## Risks
Scaling support is limited and different between NV04 and NV10. NV04 step-size calculations divide by `crtc_w - 1` and `crtc_h - 1`, so invalid tiny destinations must be filtered before programming. Register programming is immediate and has a TODO about vblank synchronization, so tearing or races are possible. BO pin/unpin order must stay balanced across update failures.

## Test/Build Signals
Build signals include successful DRM plane registration and property creation. Runtime signals include successful overlay creation logs, rejected unsupported scaling/offsets, correct color key and YCbCr matrix behavior, no BO pin leaks after disable/update, and working YUYV/UYVY plus planar formats on chipsets that advertise them.
