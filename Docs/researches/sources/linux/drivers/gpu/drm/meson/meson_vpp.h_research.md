# Research: sources/linux/drivers/gpu/drm/meson/meson_vpp.h

## Purpose
`meson_vpp.h` defines the Meson VIU/VPP-to-encoder mux selectors and declares VPP setup routines. It is the interface used by encoder and plane code to route scanout to ENCL, ENCI, or ENCP and to manage VPP initialization and interlace OSD scaler behavior.

## Important APIs/Data Structures
- Mux constants: `MESON_VIU_VPP_MUX_ENCL`, `MESON_VIU_VPP_MUX_ENCI`, and `MESON_VIU_VPP_MUX_ENCP`.
- Public declarations: `meson_vpp_setup_mux()`, `meson_vpp_setup_interlace_vscaler_osd1()`, `meson_vpp_disable_interlace_vscaler_osd1()`, and `meson_vpp_init()`.
- Forward declarations for `struct drm_rect` and `struct meson_drm` allow the header to avoid pulling in full DRM and Meson internals.

## Control Flow
The header defines no executable behavior. Callers use the mux constants during encoder mode-set and call the init/scaler helpers during startup or interlaced scanout transitions.

## Dependencies
The declared interlace scaler functions depend on DRM rectangle geometry. All functions depend on `struct meson_drm` private state supplied by the Meson DRM driver.

## Integration Points
`meson_venc.c` uses `meson_vpp_setup_mux()` when selecting ENCI, ENCP, or ENCL output. `meson_vpp.c` implements `meson_vpp_setup_mux()` and `meson_vpp_init()`. Interlaced scanout code is expected to use the scaler declarations.

## Risks
- Within the listed files, `meson_vpp_setup_interlace_vscaler_osd1()` and `meson_vpp_disable_interlace_vscaler_osd1()` are declared but not defined in `meson_vpp.c`, so builds rely on definitions outside this source pair or are vulnerable to unresolved symbols.
- Mux values are raw hardware encodings; invalid values are not type-checked.
- Interlace scaler API accepts mutable geometry by pointer, so callers must pass valid rectangles with expected coordinate semantics.

## Test/Build Signals
Build signals include successful linkage for all declared VPP helpers. Runtime signals include correct encoder routing after HDMI/CVBS/DSI modesets and stable interlaced OSD behavior where the scaler helpers are used.
