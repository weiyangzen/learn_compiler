# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_driver.c

## Purpose
This file implements high-level staged display driver lifecycle entry points. It coordinates probe, registration, user-access gating, suspend/resume, and teardown across display subsystems without containing low-level hardware programming details itself.

## Important APIs/Data Structures
- Probe stages: `intel_display_driver_early_probe()`, `intel_display_driver_probe_noirq()`, `intel_display_driver_probe_nogem()`, and `intel_display_driver_probe()`.
- Registration/removal: `intel_display_driver_register()`, `intel_display_driver_unregister()`, `intel_display_driver_remove()`, `intel_display_driver_remove_noirq()`, and `intel_display_driver_remove_nogem()`.
- PM paths: `intel_display_driver_suspend()`, `__intel_display_driver_resume()`, and `intel_display_driver_resume()`.
- Access control: `intel_display_driver_enable_user_access()`, `intel_display_driver_disable_user_access()`, `intel_display_driver_suspend_access()`, `intel_display_driver_resume_access()`, and `intel_display_driver_check_access()`.
- DRM mode-config functions: `intel_mode_funcs` and `intel_mode_config_funcs`.

## Control Flow
Probe is split around IRQ and GEM availability. Early probe detects PCH and initializes locks/hooks. No-IRQ probe initializes vblank, BIOS, power domains, workqueues, DMC, mode config, CDCLK/color/DBUF/BW/PM demand, quirks, and FBC. No-GEM probe initializes WM, PPS, GMBUS, CRTCs, DPLLs, hardware state, outputs, DP tunnel manager, disables user access, reads BIOS/hardware state, and sanitizes watermarks. Post-GEM probe initializes HDCP components, flip queues, performs the initial commit, sets up overlay, enables HPD, and initializes watermark IPC. Registration enables user access, audio, debugfs, polling, fbdev, and logs display info. Removal and unregister unwind those resources in complementary stages. Suspend saves atomic modeset state; resume replays duplicated state under modeset locks.

## Dependencies
- Linux VGA switcheroo and ACPI video.
- DRM MST, atomic helper, client event, mode config, privacy screen, print, probe helper, and vblank APIs.
- Many i915 display subsystems: BIOS, ACPI, atomic, audio, bandwidth, CDCLK, color, CRTC, cursor, DBUF, debugfs, IRQ, power, workarounds, DMC, DP tunnel, DPLL, FB/FBC/fbdev, FDI, GMBUS, HDCP, HPD, HTI, modeset setup/lock, opregion, overlay, PPS, PSR, quirks, VGA, and WM.

## Integration Points
- Called by top-level i915/parent driver code at precise lifecycle points.
- Configures DRM core `mode_config` callbacks to route framebuffer creation, mode validation, atomic check, and atomic commit into Intel display code.
- User-access gating is checked by modeset and connector-probing code to prevent user threads from touching display hardware during suspend/unload/init.
- Debugfs registration is invoked only after display registration and user access enablement.

## Risks
- Lifecycle ordering is critical; many resources are only valid after their stage and must be unwound in reverse order on errors.
- Workqueues, hotplug, polling, fbdev, MST, and HDCP interact asynchronously during removal and suspend/resume.
- Access gating depends on modeset locks and task identity; missing transitions can either block legitimate restore paths or allow unsafe user hardware access.
- The source snapshot shows a duplicated `intel_hdcp_component_init(display);` call, which should be reviewed during build/runtime validation.

## Test/Build Signals
- Build coverage validates staged entry points and mode-config callback wiring.
- Probe failure injection is enabled for `intel_display_driver_probe_noirq()`.
- Runtime validation should cover boot probe, initial modeset, hotplug, fbdev setup, suspend/resume, unload, no-display paths, and error unwinding.
