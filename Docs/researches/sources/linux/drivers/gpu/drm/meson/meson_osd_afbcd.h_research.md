# Research: sources/linux/drivers/gpu/drm/meson/meson_osd_afbcd.h

## Purpose

This header declares the AFBC decoder abstraction used by Meson OSD planes and exposes SoC-specific operation tables for GXM and G12A.

## Important APIs/Data Structures

- `MESON_G12A_AFBCD_OUT_ADDR` is the fixed internal address where the G12A Mali AFBC decoder writes decoded pixels for OSD consumption.
- `struct meson_afbcd_ops` contains lifecycle callbacks `init`, `exit`, `reset`, `enable`, `disable`, and `setup`, plus format helpers `fmt_to_blk_mode` and `supported_fmt`.
- `meson_afbcd_gxm_ops` and `meson_afbcd_g12a_ops` are exported operation tables implemented in `meson_osd_afbcd.c`.

## Control Flow

The primary plane checks framebuffer modifiers and, when AFBC is required, stores AFBC state in `priv->afbcd`. Later display commit paths call the selected operations table to initialize the decoder, program per-buffer state, enable the decoder, or reset/disable it on plane shutdown.

## Dependencies

The header includes `meson_drv.h` for `struct meson_drm` and shared Meson DRM state. It relies on DRM fourcc types through included headers in consumers for modifier and format values.

## Integration Points

`meson_plane.c` uses `fmt_to_blk_mode` for G12A OSD block mode and calls `reset`/`disable` during primary plane disable. `meson_osd_afbcd.c` provides the concrete GXM and G12A implementations, while `meson_registers.h` supplies the hardware registers used behind the abstraction.

## Risks

The abstraction assumes a single active decoder state in `priv->afbcd`, which matches current OSD1 use but is not a full multi-plane decoder manager. The fixed G12A output address is an implicit hardware contract. Optional callbacks must be checked before use, as GXM does not provide `fmt_to_blk_mode`.

## Test/Build Signals

Compile-time checks include operation-table visibility and callback signatures. Runtime signals include correct AFBC modifier acceptance, primary-plane enable with decoded output, and clean reset/disable on plane removal.
