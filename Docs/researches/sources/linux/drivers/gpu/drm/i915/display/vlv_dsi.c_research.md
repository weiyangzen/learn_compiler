# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_dsi.c

## Purpose
`vlv_dsi.c` implements the i915 MIPI DSI encoder/connector path for Valleyview, Cherryview, Broxton, and Geminilake-era platforms. It handles DSI host transfers, pipe configuration, PLL sequencing hooks, D-PHY timing setup, panel VBT sequence execution, enable/disable order, hardware state readout, and platform/DMI quirks.

## Important APIs/Data Structures
- Public entry points: `vlv_dsi_init()`, `vlv_dsi_wait_for_fifo_empty()`, and `vlv_dsi_min_cdclk()`.
- Encoder hooks wired in `vlv_dsi_init()`: `intel_dsi_compute_config`, `intel_dsi_pre_enable`, `bxt_dsi_enable`, `intel_dsi_disable`, `intel_dsi_post_disable`, `intel_dsi_get_hw_state`, and `intel_dsi_get_config`.
- DSI host operations: `intel_dsi_host_ops` with `.transfer = intel_dsi_host_transfer`.
- Timing helpers: `txbyteclkhs()`, `pixels_from_txbyteclkhs()`, `txclkesc()`, `set_dsi_timings()`, and `vlv_dphy_param_init()`.
- Platform helpers: `glk_dsi_enable_io()`, `glk_dsi_device_ready()`, `bxt_dsi_device_ready()`, `vlv_dsi_device_ready()`, `intel_dsi_prepare()`, and `intel_dsi_unprepare()`.

## Control Flow
Initialization begins in `vlv_dsi_init()`: VBT presence is required, an `intel_dsi` encoder and connector are allocated, one DSI host is created per active port, VBT panel data is loaded, D-PHY parameters are calculated, GPIO/backlight/panel objects are set up, and DMI quirks may patch mode, size, I2C, or backlight sequences.

Modeset computation runs through `intel_dsi_compute_config()`: it computes fixed-panel and pfit state, rejects doublescan, clears sync flags because DSI uses short packets, selects DSI transcoders on BXT/GLK, and delegates PLL math to `bxt_dsi_pll_compute()` or `vlv_dsi_pll_compute()`.

Enable sequencing is split across hooks. `intel_dsi_pre_enable()` waits for panel power-cycle timing, enables the DSI PLL, handles BXT regulator/reset and VLV DPO clock gating, executes VBT power/reset/init/display/backlight sequences, puts the PHY into ready/LP-11 state, programs the port, sends video-mode special packets, and enables backlight. `intel_dsi_post_disable()` performs the reverse: vblank/scaler shutdown where needed, FIFO drain, DPI disable, unprepare, display-off packets, low-power transition, PLL disable, reset/power-off VBT sequences, and panel power-off timestamping.

Hardware readout uses `intel_dsi_get_hw_state()` to check power, PLL validity, port enable or command-mode state, device-ready state, and pipe selection. `intel_dsi_get_config()` reads pclk and, on BXT/GLK, reconstructs timing from DSI registers with explicit correction for byte-clock rounding.

## Dependencies
- DRM/MIPI helpers: `drm_mipi_dsi`, atomic connector helpers, mode validation, and panel orientation properties.
- i915 display infrastructure: `intel_dsi`, `intel_dsi_vbt`, `intel_panel`, `intel_backlight`, `intel_pfit`, `intel_de`, `intel_display_power`, `skl_scaler`, and FIFO underrun reporting.
- Register and PLL headers in this group: `vlv_dsi_regs.h`, `vlv_dsi_pll.h`, and `vlv_sideband.h`.
- DMI matching for device-specific quirks.

## Integration Points
- Owns the DSI encoder registration path and exposes DSI as `INTEL_OUTPUT_DSI`.
- Integrates VBT panel sequences through `intel_dsi_vbt_exec_sequence()` and GPIO initialization through `intel_dsi_vbt_gpio_init()`.
- Calls PLL code in `vlv_dsi_pll.c` for link clock compute, enable, disable, readout, and clock reset.
- Uses sideband FLISDSI access for VLV rcomp/bandgap programming.
- Cooperates with backlight, panel fixed-mode, connector property, and fastboot current-mode readout paths.

## Risks
- Enable/disable ordering is hardware-sensitive; changing PLL, panel sequence, device-ready, or port-enable order can produce hangs or blank panels.
- `intel_dsi_host_transfer()` returns `4 + payload_length` and carries a FIXME for reads/writes, so callers should not assume byte-accurate MIPI transfer accounting.
- `intel_dsi_device_ready()` has a redundant Geminilake condition in the BXT branch; functionally Broxton still reaches `bxt_dsi_device_ready()`, but the branch shape is a maintenance hazard.
- BXT register access can hang if the DSI PLL is enabled with invalid dividers; `intel_dsi_get_hw_state()` explicitly avoids register reads when `bxt_dsi_pll_is_enabled()` fails.
- Timing math contains rounding compensation and FIXME comments for burst/command mode and pixel overlap, so readout and crtc clock values are approximate in some modes.
- Several device quirks cast or patch VBT-derived data; regressions may be limited to specific tablets and hard to catch without DMI coverage.

## Test/Build Signals
- Build coverage requires `CONFIG_DRM_I915` and the display subsystem.
- Runtime signals include DSI PLL lock logs, FIFO-empty timeout errors, MIPI IO/PHY stop-state timeout errors, and panel VBT sequence failures.
- Relevant tests are i915 display modeset, suspend/resume, fastboot, panel power-cycle, backlight, and command/video mode DSI tests on VLV/CHV/BXT/GLK hardware.
