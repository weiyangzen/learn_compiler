# Research: sources/linux/drivers/gpu/drm/meson/meson_viu.c

## Purpose
`meson_viu.c` initializes and controls the Meson Video Input Unit OSD path. It sets color-space conversion matrices and LUTs, resets OSD1 while preserving selected state, configures AFBC unpack/routing for GXM and G12A families, initializes FIFO/blend paths, disables unsupported paths, and records OSD1 runtime state.

## Important APIs/Data Structures
- Public helpers: `meson_viu_osd1_reset()`, `meson_viu_g12a_enable_osd1_afbc()`, `meson_viu_g12a_disable_osd1_afbc()`, `meson_viu_gxm_enable_osd1_afbc()`, `meson_viu_gxm_disable_osd1_afbc()`, and `meson_viu_init()`.
- Internal selectors: `enum viu_matrix_sel_e` chooses OSD matrix versus OSD EOTF matrix; `enum viu_lut_sel_e` chooses EOTF versus OETF LUTs.
- Static coefficient tables: `RGB709_to_YUV709l_coeff`, `eotf_bypass_coeff`, `eotf_33_linear_mapping`, and `oetf_41_linear_mapping`.
- AFBC reorder macros encode Mali AFBCD channel order for ARGB and ABGR-style formats.

## Control Flow
`meson_viu_init()` disables OSD1/OSD2, loads legacy GXL/GXM HDR matrix/LUT state or G12A wrap-matrix state, initializes OSD FIFO thresholds based on SoC family, programs alpha replacement, disables VD1 AFBC, initializes luma FIFO defaults, and for G12A sets blend routing and disables AFBC. It also disables GXM AFBC and clears `priv->viu` state flags.

`meson_viu_osd1_reset()` saves OSD1 FIFO/control registers, pulses the OSD1 reset bit, restores the saved registers, and reloads conversion matrix state. G12A AFBC enable sets Mali unpack, selects channel reorder based on `priv->afbcd.format`, and routes OSD1 through AFBCD; disable reverses the route and unpack bit. GXM AFBC toggles the `MALI_AFBC_MISC` field in `VIU_MISC_CTRL1`.

## Dependencies
The file depends on `meson_drv.h` for private state and compatibility helpers, `meson_registers.h` for register offsets and bitfields, and DRM fourcc values for AFBC channel ordering decisions. It uses Linux `FIELD_PREP()` and MMIO write helpers.

## Integration Points
Plane/update code depends on VIU OSD register definitions and initialized state when scanning out buffers. AFBC code updates `priv->afbcd.format` and then calls the GXM/G12A AFBC helpers. VENC/VPP output selection consumes the VIU scanout configured here.

## Risks
- Matrix and LUT programming is tightly coupled to SoC generation; applying the wrong path can distort colors.
- OSD1 reset restores only two registers and matrix state, so future OSD state additions may need preservation.
- AFBC channel reorder currently handles ABGR/XBGR specially and defaults to ARGB ordering for other formats.
- FIFO and blend register values are hardware-tuned constants with limited local validation.

## Test/Build Signals
Build signals include successful resolution of DRM fourcc constants and Meson register macros. Runtime validation should check RGB and AFBC scanout on GXL/GXM/G12A, OSD reset behavior, absence of green/pink distortion after bootloader handoff, and stable OSD FIFO behavior under modeset.
