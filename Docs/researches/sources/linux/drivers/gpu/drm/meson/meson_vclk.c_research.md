# Research: sources/linux/drivers/gpu/drm/meson/meson_vclk.c

## Purpose

This file implements Meson video clock programming for CVBS, HDMI CEA/VIC modes, and HDMI DMT modes. It configures HDMI PLL parameters, video PLL dividers, VCLK/VCLK2 gates and muxes, ENCI/ENCP/VDAC/HDMI-TX clock selections, and mode-frequency validation.

## Important APIs/Data Structures

- `meson_vclk_dmt_supported_freq()` validates arbitrary DMT pixel clocks by deriving a PLL frequency and searching OD/M/frac parameters.
- `meson_vclk_vic_supported_freq()` validates CEA/VIC clock tuples against the static `params[]` table and SoC PHY limits.
- `meson_vclk_setup()` is the exported programming entry point for CVBS, HDMI, and DMT targets.
- `struct meson_vclk_params params[]` describes supported HDMI PLL, PHY, VCLK, VENC, pixel, OD, vid_pll, and vclk divider combinations.
- Internal helpers include `meson_vid_pll_set`, `meson_venci_cvbs_clock_config`, HDMI PLL parameter computation/validation, and `meson_vclk_set`.

## Control Flow

CVBS setup programs a fixed 1.485 GHz HDMI PLL by SoC, selects VCLK2, divides to 27 MHz, and enables ENCI/VDAC clocks. DMT validation multiplies pixel clock by 10 for the HDMI PHY path, applies package limits, and searches generic PLL parameters. HDMI CEA validation matches `phy_freq` and `vclk_freq` against exact or 1000/1001 table variants. HDMI setup derives HDMI-TX and VENC dividers from requested frequencies, finds a matching table entry, filters ambiguous ENCI/DDR cases, selects alternate fractional clocks when needed, then calls `meson_vclk_set`. The final setter programs HDMI system clock, HDMI PLL, vid PLL divider, VCLK divider, HDMI-TX pixel mux/gate, ENCI or ENCP mux/gate, and VCLK enable.

## Dependencies

The file uses Linux regmap polling/update APIs through `priv->hhi`, DRM mode status values, Meson SoC compatibility helpers, SoC/package limits in `priv->limits`, and public definitions from `meson_vclk.h`.

## Integration Points

`meson_encoder_hdmi.c` calls validation and setup for HDMI modes. `meson_encoder_cvbs.c` calls setup for composite output. The programmed clocks feed VENC blocks, VDAC, and HDMI-TX, and must match VENC timing programmed in `meson_venc` helpers and PHY setup in `meson_dw_hdmi.c`.

## Risks

PLL programming uses large SoC-specific magic constants and several poll return values are ignored. G12A PLL locking loops until success without a bounded retry count. Frequency support is table-driven for VIC modes, so unsupported but theoretically programmable combinations fail validation. Deep-color and some 2K/4K 10-bit support is explicitly missing. Wrong ENCI versus ENCP selection can produce valid clocks routed to the wrong encoder.

## Test/Build Signals

Build requires Meson DRM state with HHI regmap and DRM mode status types. Runtime tests should cover CVBS 27 MHz output, 27/54/74.25/148.5/297/594 MHz HDMI families, 1000/1001 variants, YUV420 half-pixel-clock paths, DMT clock generation, SoC max PHY limits, and PLL lock behavior on GXBB, GXL/GXM, and G12A.
