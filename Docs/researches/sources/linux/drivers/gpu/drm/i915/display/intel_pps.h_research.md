# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pps.h

## Purpose
`intel_pps.h` declares the public panel power sequencer interface for i915 display code. It exposes locking, panel VDD, panel power, backlight power, initialization, reset, platform-specific VLV/BXT helpers, register-unlock setup, debugfs registration, and lock-state assertion hooks.

## Important APIs and Data Structures
- `intel_pps_lock()` and `intel_pps_unlock()` return/consume `struct ref_tracker *` wakerefs; `with_intel_pps_lock()` provides a scoped locking macro.
- VDD and panel power APIs include locked and unlocked variants: `intel_pps_vdd_on_unlocked()`, `intel_pps_vdd_off_unlocked()`, `intel_pps_on_unlocked()`, `intel_pps_off_unlocked()`, `intel_pps_vdd_on()`, `intel_pps_vdd_off()`, `intel_pps_vdd_off_sync()`, `intel_pps_on()`, `intel_pps_off()`, `intel_pps_have_panel_power_or_vdd()`, and `intel_pps_wait_power_cycle()`.
- Backlight APIs are `intel_pps_backlight_on()`, `intel_pps_backlight_off()`, and `intel_pps_backlight_power()`.
- Initialization and lifecycle APIs are `intel_pps_init()`, `intel_pps_init_late()`, `intel_pps_encoder_reset()`, `intel_pps_setup()`, `intel_pps_unlock_regs_wa()`, and `intel_pps_connector_debugfs_add()`.
- VLV/BXT-specific APIs track pipe/port PPS state and reset all sequencers: `vlv_pps_pipe_init()`, `vlv_pps_pipe_reset()`, `vlv_pps_backlight_initial_pipe()`, `vlv_pps_port_enable_unlocked()`, `vlv_pps_port_disable()`, `vlv_pps_reset_all()`, and `bxt_pps_reset_all()`.

## Control Flow
Callers use `with_intel_pps_lock()` or the explicit lock/unlock pair when operating on unlocked PPS helpers. Higher-level enable/disable paths use the locked wrappers for panel VDD, panel power, and backlight power. Display initialization sets up the PPS MMIO base, initializes each eDP encoder, performs late VBT-dependent initialization, and uses reset helpers after suspend/resume or platform-wide sequencer reset events.

## Dependencies
The header includes `<linux/types.h>` and forward-declares display, connector, encoder, CRTC-state, DP, pipe, and ref-tracker types. The implementation depends on display power-domain management, DP/eDP encoder structures, PPS MMIO registers, platform-specific port detection, debugfs, and workqueue handling.

## Integration Points
- DP/eDP AUX code uses VDD and power-check helpers.
- Backlight code uses the backlight PPS hooks for eDP panels.
- Encoder enable/disable and reset code uses VLV/BXT and generic PPS initialization hooks.
- Display setup code calls `intel_pps_setup()` and `intel_pps_unlock_regs_wa()`.
- Debugfs connector setup calls `intel_pps_connector_debugfs_add()`.

## Risks
Unlocked APIs require the PPS mutex and the correct power-domain reference discipline; using them without the helper lock can deadlock or access unpowered registers. The scoped locking macro depends on the `intel_pps_unlock()` convention of returning `NULL` to terminate the loop. VLV helpers are intentionally usable for all DP ports, while most generic PPS power helpers are eDP-only in implementation, so caller assumptions must match the platform path.

## Test and Build Signals
Compile signals include correct availability of ref-tracker, encoder, connector, CRTC-state, and pipe declarations. Runtime coverage is provided by eDP panel enable/disable, AUX transactions, backlight power control, suspend/resume reset, VLV/CHV pipe tracking, and debugfs timing output.
