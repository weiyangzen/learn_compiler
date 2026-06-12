# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cdclk.c

## Purpose
`intel_cdclk.c` manages CDCLK and RAWCLK for the i915 display engine. It reads, calculates, validates, and programs the core display clock across many Intel platform generations, tracks CDCLK as a global atomic state, sequences clock changes around plane updates, exposes raw clock discovery, and registers debugfs reporting.

## Important APIs and Data Structures
- `struct intel_cdclk_state` is the global atomic CDCLK state: logical and actual configs, per-pipe minimum CDCLK/voltage, DBUF minimum, sync pipe, forced minimum, enabled/active pipe masks, and whether pipes must be disabled for the transition.
- `struct intel_cdclk_funcs` is the platform backend with `get_cdclk`, `set_cdclk`, `modeset_calc_cdclk`, and `calc_voltage_level`.
- `struct intel_cdclk_vals` describes table-driven BXT+ CDCLK entries: `cdclk`, `refclk`, `waveform`, and PLL ratio.
- Public APIs include hardware lifecycle (`intel_cdclk_init_hw()`, `intel_cdclk_uninit_hw()`, `intel_update_cdclk()`, `intel_update_max_cdclk()`), atomic integration (`intel_cdclk_atomic_check()`, `intel_set_cdclk_pre_plane_update()`, `intel_set_cdclk_post_plane_update()`), state helpers, rawclk readout, prefill helpers, and debugfs registration.

## Control Flow
Platform setup calls `intel_init_cdclk_hooks()` to select function tables and CDCLK tables based on display version and platform flags. Hardware init sanitizes SKL or BXT+ CDCLK state and may program a safe initial clock. `intel_cdclk_read_hw()` snapshots current hardware into global state.

Atomic validation starts in `intel_cdclk_atomic_check()`. It updates enabled/active pipe masks, recalculates per-CRTC minimum CDCLK and voltage, asks DBUF bandwidth code for its minimum, detects forced-minimum changes, then calls `intel_modeset_calc_cdclk()` when needed. The calculation chooses platform-specific actual/logical CDCLK values, serializes commits if hardware or DG2 PCode pipe count must change, and determines whether the transition can use crawl, squash, crawl-plus-squash, CD2X divider sync to one pipe, or must modeset all pipes.

Commit programming is split. `intel_set_cdclk_pre_plane_update()` increases CDCLK or raises voltage before plane updates and handles DG2 PCode pre-notify. `intel_set_cdclk_post_plane_update()` applies final state after plane updates, especially decreases. `intel_set_cdclk()` wraps backend programming with PSR pause/resume, audio pre/post notifications, and AUX/GMBUS locking. BXT+ programming handles PLL enable/disable, PLL crawl, CDCLK squash waveform, CD2X divider selection, MDCLK ratio programming, and PCode notifications as required.

## Dependencies
This file depends on many display subsystems: atomic state helpers, CRTC/plane state, DBUF bandwidth and MDCLK ratio updates, audio, PSR, FBC, IPS, VDSC, DSI, display workarounds, display power domains, PCode mailbox access, PCI config reads, VLV sideband/PUnit/clock helpers, and register definitions from display, MCHBAR, and watermark headers. RAWCLK paths depend on PCH type and strap registers.

## Integration Points
CDCLK is central to modeset validation: CRTC pixel rate, plane requirements, DBUF bandwidth, audio, FBC, IPS, DSI, and VDSC all contribute to `intel_crtc_min_cdclk()`. Commit code uses the pre/post update hooks around plane programming. DBUF code receives MDCLK/CDCLK ratio updates on Xe2LPD+. PCode is notified for SKL/BXT-era frequency changes and DG2 display configuration changes. Debugfs exposes current and maximum clock values through `i915_cdclk_info`.

## Risks
The file contains many platform-specific tables and workarounds; incorrect platform dispatch can select an invalid CDCLK table or voltage-level function. Clock transitions are timing-sensitive: some require all pipes disabled, while crawl/squash/CD2X paths can happen with active pipes only under strict conditions. Sanitization uses sentinel VCO values to force full reprogramming; accidentally treating that as a valid VCO could choose an unsafe path. Voltage-level assumptions are monotonic and may need updates for future platforms. PCode sequencing and AUX/GMBUS locking protect dependent hardware; omissions can cause underruns, failed mailbox requests, or broken AUX/backlight timing.

## Test and Build Signals
Build coverage should include all platform tables, register constants, function-table initializers, and exported helper signatures. Runtime signals include DRM debug dumps of current/new CDCLK, max CDCLK/dotclock logs, PCode error messages, PLL lock/unlock timeouts, and warnings when software and hardware state do not match. Validation should include atomic modesets that increase/decrease CDCLK, no-pipe idle states, single-active-pipe CD2X updates, crawl/squash-capable transitions, DG2 pipe-count notifications, suspend/resume sanitization, rawclk readout on PCH variants, and debugfs output.
