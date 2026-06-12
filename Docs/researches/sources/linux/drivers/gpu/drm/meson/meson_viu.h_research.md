# Research: sources/linux/drivers/gpu/drm/meson/meson_viu.h

## Purpose
`meson_viu.h` publishes VIU OSD register bit definitions and public VIU helper prototypes. It is the shared contract for code that configures Meson OSD scanout format, endian/layout bits, interlace flags, alpha replacement, AFBC data path selection, OSD reset, AFBC enable/disable, and VIU initialization.

## Important APIs/Data Structures
- OSD block config defines cover canvas selection, endianness, block mode, RGB/YUV output, 16/24/32-bit color matrix selections, and Mali AFBC color modes.
- Control bits include `OSD_ENABLE`, `OSD_MEM_LINEAR_ADDR`, `OSD_BLK0_ENABLE`, `OSD_GLOBAL_ALPHA_SHIFT`, `OSD_DPATH_MALI_AFBCD`, `OSD_REPLACE_EN`, and `OSD_PENDING_STAT_CLEAN`.
- Public functions include `meson_viu_osd1_reset()`, G12A/GXM AFBC enable/disable helpers, and `meson_viu_init()`.

## Control Flow
The header has no runtime flow. It lets plane, AFBC, and initialization code compose OSD register values and call the VIU implementation functions during driver init, plane enable/update, and AFBC transitions.

## Dependencies
The macros use `BIT()`, so includers must already have Linux bit helpers available through surrounding headers. The prototypes use `struct meson_drm`, which is not forward-declared in this header and must be known to includers.

## Integration Points
`meson_viu.c` implements the declared helpers. Meson plane code uses the format and control macros when programming OSD block configuration and control registers. AFBC management uses the data-path and Mali mode constants to route compressed buffers.

## Risks
- The header exposes raw bit encodings, so invalid combinations can be constructed by callers.
- Lack of a local forward declaration for `struct meson_drm` makes include ordering more fragile.
- Format constants are register encodings rather than DRM formats, so callers must map DRM fourcc values carefully.

## Test/Build Signals
Compile signals include clean inclusion from all Meson DRM files that use VIU macros and prototypes. Runtime signals include correct OSD format selection for RGB565/RGB888/XRGB8888, stable AFBC path toggling, and no include-order regressions.
