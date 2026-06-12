# Research: sources/linux/drivers/gpu/drm/meson/meson_venc.c

## Purpose
`meson_venc.c` programs the Amlogic Meson video encoder blocks used by the DRM driver. It contains fixed timing tables for CVBS PAL/NTSC and HDMI VIC modes, mode-validation helpers, HDMI/DMT timing translation, ENCL setup for MIPI DSI, ENCI setup for analog CVBS, gamma loading for LCD output, vsync interrupt control, and encoder shutdown/init sequencing.

## Important APIs/Data Structures
- Public mode APIs: `meson_venc_hdmi_supported_mode()`, `meson_venc_hdmi_supported_vic()`, `meson_venc_hdmi_venc_repeat()`, `meson_venc_hdmi_mode_set()`, `meson_venc_mipi_dsi_mode_set()`, `meson_venci_cvbs_mode_set()`, `meson_venci_get_field()`, `meson_venc_enable_vsync()`, `meson_venc_disable_vsync()`, and `meson_venc_init()`.
- Exported CVBS profiles: `meson_cvbs_enci_pal` and `meson_cvbs_enci_ntsc`.
- HDMI timing tables are stored in `union meson_hdmi_venc_mode` instances and indexed by `meson_hdmi_venc_vic_modes`.
- `meson_encl_gamma_table` is a 256-entry linear ramp loaded per RGB channel by `meson_encl_load_gamma()`.

## Control Flow
HDMI mode setup first decides whether the mode is an interlaced ENCI/DBLCLK path or a progressive ENCP path. If the VIC is known, it uses a static table; otherwise it synthesizes an ENCP DMT timing block from `drm_display_mode`. It then derives data-enable and sync positions, handles VENC/HDMI pixel repetition, selects YCbCr ordering/YUV420 behavior, programs encoder registers, routes VPP to ENCI or ENCP, and updates `priv->venc.current_mode`.

MIPI DSI setup computes ENCL timing values from the DRM mode, routes VPP to ENCL, disables and reprograms ENCL, configures TTL data-enable/hsync/vsync windows, enables dithering, and records `MESON_VENC_MODE_MIPI_DSI`. CVBS setup returns early if the requested PAL/NTSC mode is already current, then programs ENCI filter, timing, DAC, upsampler, saturation/contrast/brightness/hue, VPP mux, and current mode.

Initialization powers down analog/HDMI output, disables all encoders, disables vsync, and marks the mode as `MESON_VENC_MODE_NONE`.

## Dependencies
This file depends on Meson DRM private state in `struct meson_drm`, register definitions from `meson_registers.h`, VPP routing helpers from `meson_vpp.h`, and SoC compatibility tests such as `meson_vpu_is_compatible()`. It uses Linux MMIO helpers, regmap writes to HHI registers, DRM display-mode flags, and timeout polling for gamma register readiness.

## Integration Points
Bridge/connector code calls the HDMI, DSI, and CVBS mode-set functions when committing a display mode. `meson_vpp_setup_mux()` connects the VIU/VPP pipeline to the selected encoder. Vsync enable/disable is tied to interrupt handling elsewhere through `VENC_INTCTRL` and HHI gate bit 25. The exported support helpers are used by mode validation and HDMI clock logic.

## Risks
- The HDMI path is register-heavy and has many interdependent derived timing values; small arithmetic changes can shift sync/data-enable windows.
- The static VIC table only covers selected CEA modes; unsupported VICs fall back to DMT-style ENCP programming.
- MIPI DSI and CVBS routines rely on magic register values and ordering-sensitive encoder enable/disable sequences.
- `meson_venci_get_field()` is declared in the header but not exported in this file, unlike several other public helpers.
- Gamma loading only warns on timeout and continues, so hardware stalls may result in partial or missing gamma state.

## Test/Build Signals
Compile coverage requires this file to build with the Meson DRM driver and resolve all register macros and exported symbols. Runtime signals include successful HDMI VIC/DMT modes, PAL/NTSC CVBS output, DSI panel timing, vsync interrupts for ENCI/ENCL paths, and absence of gamma timeout warnings.
