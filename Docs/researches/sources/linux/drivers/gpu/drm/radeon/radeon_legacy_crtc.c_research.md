# Research: sources/linux/drivers/gpu/drm/radeon/radeon_legacy_crtc.c

## Purpose
This file programs pre-Atom/legacy Radeon CRTCs for modesetting. It handles RMX panel scaling, framebuffer base/pitch programming, CRTC timing registers, PLL setup, DPMS, cursor reset integration, and legacy DRM CRTC helper registration.

## Important APIs/data structures
- `radeon_crtc_set_base()` and `radeon_crtc_do_set_base()` pin scanout BOs, compute offsets, tiling bits, pitch, and display base registers.
- `radeon_set_crtc_timing()` writes horizontal/vertical total and sync registers.
- `radeon_set_pll()` computes and programs PPLL/P2PLL state for CRTC pixel clocks.
- `radeon_crtc_dpms()` enables/disables CRTC display, sync, vblank, and PM clock state.
- `radeon_legacy_init_crtc()` attaches `legacy_helper_funcs`.
- Internal helpers include `radeon_legacy_rmx_mode_set()`, PLL atomic update wait/write helpers, and `radeon_compute_pll_gain()`.

## Control flow
Mode setting calls base programming first, then timing, PLL, overscan, RMX scaling for CRTC0, and cursor reset. Base programming validates framebuffer format, reserves and pins the BO in VRAM under the 27-bit legacy CRTC address limit, handles old-FB unpin retry for small VRAM devices, derives tiled or linear offset from x/y, writes base/offset/pitch registers, and updates bandwidth. Timing setup computes register fields from adjusted mode and invokes TV adjustments when the CRTC drives TV. PLL setup chooses PPLL or P2PLL, applies LVDS BIOS dividers where available, adjusts for TV encoders, writes PLL registers with atomic update handshakes, and delays for lock.

## Dependencies
The file depends on DRM CRTC/framebuffer helpers, Radeon BO/object APIs, PLL computation, register macros, TV adjustment functions, PM clock recomputation, bandwidth update, cursor reset, vblank helpers, and mode structures from `radeon_mode.h`.

## Integration points
Legacy encoders call into and are called by this CRTC code through DRM helper sequencing. `radeon_legacy_tv.c` adjusts CRTC and PLL register values for TV output. The object layer supplies scanout pin/unpin and tiling flags. KMS vblank uses the CRTC enable state and helper registration.

## Risks
Register programming is highly ASIC- and CRTC-specific. Microtiled scanout is flagged as an error; macrotiling offset math differs for R300 and older chips. PLL updates contain known workarounds for R300 and mobile panels. Mode reconfiguration disables all CRTCs during prepare because hardware can wedge if one CRTC is reconfigured while another runs.

## Test/build signals
Runtime signals include successful modeset on legacy ASICs, correct LVDS scaling, stable PLL lock, no scanout pin failures on low-VRAM devices, and working CRTC DPMS/vblank transitions. Build coverage should include legacy Radeon display support and framebuffer/TTM object APIs.
