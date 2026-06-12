# Research: sources/linux/drivers/gpu/drm/gma500/cdv_intel_display.c

## Purpose
This file implements Cedarview CRTC mode-setting and clock programming, including DPLL sideband access, PLL limit tables, DP M/N integration, pipe timing registers, watermark/self-refresh updates, and mode readback.

## Important APIs/Data Structures
Exports include `cdv_sb_read()`, `cdv_sb_write()`, `cdv_sb_reset()`, `cdv_disable_sr()`, `cdv_update_wm()`, `cdv_intel_crtc_mode_get()`, `cdv_intel_helper_funcs`, and `cdv_clock_funcs`. Core data includes `cdv_intel_limits[]` and `struct gma_clock_t` / `struct gma_limit_t` from shared display headers.

## Control Flow
Mode set determines the attached encoder type, selects reference clock, chooses a PLL limit table, finds or fixes PLL settings, configures DP M/N when needed, programs pipe bpc and plane control, writes preliminary DPLL state, programs sideband DPLL M/N/P and lane registers, enables LVDS pins when needed, writes timing registers, plane source/stride/base, and enables the pipe/plane through common DPMS flow. Watermark code distinguishes single-pipe and dual-pipe activity and enables or disables self-refresh accordingly. Sideband helpers wait for the SB packet engine to become idle before read/write transactions.

## Dependencies
Depends on DRM CRTC helpers, common GMA display helpers, Cedarview DP helpers for M/N, framebuffer/GEM integration through base programming, power management wrappers, and extensive psb register definitions.

## Integration Points
`cdv_chip_ops` points to `cdv_intel_helper_funcs` and `cdv_clock_funcs`. Common CRTC initialization uses these helper functions for Cedarview pipes. DP output code relies on `cdv_intel_dp_set_m_n()` being called from this mode-set path.

## Risks
Clock programming is tightly tied to Cedarview undocumented sideband registers and hardcoded BIOS-derived values. Some failure paths return 0 from a DRM helper callback even after logging errors. Watermark constants are hardware magic values. DP/eDP reference-clock selection differs by pipe and SKU, so regressions can be display-specific.

## Test/Build Signals
Test modes on LVDS, CRT/HDMI, DP, and eDP with pipe A and B. Validate PLL programming through successful link/display lock, no underruns after watermark updates, mode readback matching programmed timings, and suspend/resume recovery through common save/restore.
