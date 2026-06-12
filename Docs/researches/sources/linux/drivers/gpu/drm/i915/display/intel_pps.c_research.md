# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pps.c

## Purpose
`intel_pps.c` implements i915 panel power sequencing for eDP/LVDS-style panels. It selects and initializes the hardware power sequencer, manages panel VDD and panel power, sequences backlight power bits, handles platform-specific Valleyview/Cherryview and Broxton/Gemini Lake behavior, reads/derives panel timing delays, exposes debugfs panel timing data, and provides register-unlock/setup helpers.

## Important APIs and Data Structures
- Lock helpers `intel_pps_lock()` and `intel_pps_unlock()` combine a display-core power-domain reference with `display->pps.mutex`; `with_intel_pps_lock()` wraps the pair.
- Public power APIs include `intel_pps_vdd_on()`, `intel_pps_vdd_off()`, `intel_pps_vdd_off_sync()`, `intel_pps_on()`, `intel_pps_off()`, `intel_pps_wait_power_cycle()`, and unlocked variants for callers already holding the PPS mutex.
- Backlight APIs are `intel_pps_backlight_on()`, `intel_pps_backlight_off()`, and `intel_pps_backlight_power()`.
- Initialization/reset APIs include `intel_pps_init()`, `intel_pps_init_late()`, `intel_pps_encoder_reset()`, `intel_pps_setup()`, `vlv_pps_pipe_init()`, `vlv_pps_pipe_reset()`, `vlv_pps_port_enable_unlocked()`, `vlv_pps_port_disable()`, `vlv_pps_reset_all()`, and `bxt_pps_reset_all()`.
- `struct pps_registers` groups the selected PP control, status, on-delay, off-delay, and divisor registers.
- `struct intel_pps_delays` values in `intel_dp->pps` hold BIOS, VBT, spec, and final timing delays; runtime fields track `pps_idx`, `vlv_pps_pipe`, `vlv_active_pipe`, `bxt_pps_reset`, `want_panel_vdd`, `vdd_wakeref`, timestamps, and delayed VDD-off work.

## Control Flow
`intel_pps_setup()` selects the MMIO base for the platform. `intel_pps_init()` marks PPS initialization active, initializes delayed work and timestamps, picks the initial sequencer under the PPS lock, initializes delays and registers, and reconciles any BIOS-left-on VDD. A later VBT-aware pass can adjust the sequencer index and recompute delays.

Sequencer selection is platform-specific. Valleyview/Cherryview map PPS to pipes, discover or steal a free pipe sequencer, initialize port-select bits, and may kick the sequencer by briefly enabling the DP port. Broxton/Gemini Lake and PCH platforms use PPS indices, prefer VBT backlight controller data, fall back to an active or VDD-on sequencer, and validate second-PPS availability where required.

VDD sequencing forces `EDP_FORCE_VDD`, takes the AUX power-domain wakeref, waits for panel power-cycle delay when needed, delays before AUX if the panel was off, and later disables or schedules delayed disable of VDD. Panel power-on waits for the power-cycle guard, programs `PANEL_POWER_ON` and reset bits, waits for `PP_STATUS` to reach idle-on, and records the power-on timestamp. Panel power-off clears power, reset, VDD, and backlight bits, waits for idle-off, records the off timestamp, invalidates source OUI, and drops the VDD wakeref. Backlight on/off waits are handled manually around the `EDP_BLC_ENABLE` bit.

Delay initialization reads BIOS/hardware values, VBT panel values, and eDP spec defaults, then uses the max of BIOS and VBT or falls back to spec values. Backlight delays are overridden to one PPS unit because the driver waits manually; power-cycle delay is rounded to hardware granularity. Register initialization writes PP_ON, PP_OFF, PP_DIVISOR or the newer control-register cycle-delay field, and includes platform port-select bits where present.

## Dependencies
The file depends on Linux debugfs, iopoll, workqueue, jiffies, and DRM print helpers. i915 dependencies include DP and digital-port types, display MMIO helpers, display power domains, DPLL/DPIO helpers for VLV/CHV kicks, LVDS/DP port detection helpers, quirks, VBT panel data, PPS register definitions, platform/PCH predicates, and AUX power-domain management.

## Integration Points
- eDP AUX and panel code call VDD helpers before AUX transactions and panel power helpers during enable/disable.
- Backlight code may call `intel_pps_backlight_power()` and the backlight on/off helpers.
- Display init/resume paths call `intel_pps_setup()`, `intel_pps_init()`, `intel_pps_init_late()`, and `intel_pps_encoder_reset()`.
- VLV/CHV DP port enable/disable paths use the pipe tracking helpers for all DP ports, not only eDP.
- Debugfs exposes `i915_panel_timings` on eDP connectors.
- Register definitions come from `intel_pps_regs.h`, while platform detection and port-enable checks come from adjacent display files.

## Risks
Lock ordering is critical: the code intentionally takes a power-domain reference before `display->pps.mutex` to avoid deadlocks with power-domain mutexes. VDD wakeref tracking must match hardware VDD state, including BIOS-left-on VDD and delayed-off work. VLV/CHV sequencer stealing can affect another encoder if active-pipe tracking is stale. Timing values mix PPS 100-us units, milliseconds, and hardware 100-ms cycle granularity; wrong conversion can cause flicker, panel failures, or excessive waits. Register layouts differ across PCH, VLV/CHV, BXT/GLK, and newer platforms. Some paths skip non-eDP ports, while VLV pipe tracking intentionally runs for all DP ports, so caller context matters.

## Test and Build Signals
Build coverage needs PPS register macros, display power, DP, LVDS, DPIO/DPLL, quirks, and debugfs support. Runtime signals include DRM debug logs for selected sequencer, delay sources, register programming, VDD/panel transitions, and errors for state mismatch or panel-status timeout. Useful validation covers boot with BIOS-enabled panel/VDD, suspend/resume, eDP AUX access with VDD forced, panel enable/disable cycles, delayed VDD-off cancellation, backlight sysfs power toggles, VLV/CHV sequencer stealing, BXT/GLK reset reprogramming, dual-PPS PCH platforms, debugfs timing readout, and register-unlock assertions on pre-DDI platforms.
