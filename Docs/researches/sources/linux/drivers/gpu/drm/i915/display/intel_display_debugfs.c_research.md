# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_debugfs.c

## Purpose
This source file registers and implements i915 display debugfs nodes. It exposes read-only display state dumps and several controlled write/debug knobs for FIFO underrun reset, DSC/FEC forcing, DSC bpc/output/fractional-bpp forcing, joiner forcing, LPSP capability/status, per-CRTC current bpc, pipe identity, and optional vblank evade update statistics.

## Important APIs/Data Structures
- Public registration APIs: `intel_display_debugfs_register()`, `intel_connector_debugfs_add()`, and `intel_crtc_debugfs_add()`.
- Main display info callbacks: `intel_display_caps()`, `i915_display_info()`, `i915_gem_framebuffer_info()`, `i915_shared_dplls_info()`, `i915_ddb_info()`, `i915_lpsp_status()`, and `i915_dp_mst_info()`.
- Connector/CRTC formatting helpers: `intel_connector_info()`, `intel_crtc_info()`, `intel_plane_info()`, `intel_scaler_info()`, `intel_seq_print_mode()`.
- Debug write file operations for FIFO underrun reset and DSC/joiner controls.
- `intel_display_debugfs_list[]`: DRM info list registered at the display debugfs root.

## Control Flow
Global debugfs registration creates the FIFO underrun reset file, DRM info-list entries, and delegates to BIOS, CDCLK, DMC, DP test, FBC, HPD, opregion, PSR, WM, and display-param debugfs registration. The display-info path takes a runtime PM wakeref, locks modesets, walks CRTCs and connectors, prints state, then releases locks and RPM references. Connector registration conditionally adds DSC and joiner files based on connector type, display version, MST status, and joiner capability. CRTC registration adds optional update statistics and per-CRTC state files.

## Dependencies
- Linux debugfs and string helpers.
- DRM debugfs, EDID, file, fourcc, print, and driver helpers.
- Many i915 display modules: ALPM, BO, CRTC, DE, power, RPM, DMC, DP/MST/test, DRRS, FB/FBC/fbdev, HDCP, HDMI, HPD, link bandwidth, panel/PPS/PSR/VDSC/WM/TC, and IPS.

## Integration Points
- Called from `intel_display_driver_register()` after display outputs and audio are initialized.
- Per-connector and per-CRTC additions rely on DRM core debugfs entries already existing.
- Write knobs mutate live connector/DP state such as `force_dsc_en`, `force_dsc_bpc`, `force_dsc_output_format`, `force_dsc_fractional_bpp_en`, and `force_joined_pipes`, influencing later modeset decisions.
- State dump functions integrate with mode-config locks, runtime PM, DPLL state, plane state, connector state, and MST topology managers.

## Risks
- Debugfs write handlers affect live modeset behavior and need correct locking and validation to avoid stale connector or encoder state.
- Several show paths return `-ENODEV` when connectors are disconnected or lack active CRTCs; tooling should handle that.
- Locking order around `connection_mutex`, CRTC mutexes, and modeset backoff is important for DSC/FEC reporting.
- Visible duplicate source lines in this subset, such as repeated `seq_printf`/RPM put/declaration patterns, are build-review signals.

## Test/Build Signals
- `CONFIG_DEBUG_FS` gates public entry points through the header.
- Build coverage should verify file operations, debugfs registration, and helper declarations.
- Runtime signals include successful creation/read/write of debugfs files, modeset lockdep cleanliness, connector hotplug cases, DSC-capable DP/eDP testing, MST topology dumps, and FIFO underrun re-arm behavior.
