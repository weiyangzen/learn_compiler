# Research: sources/linux/drivers/gpu/drm/i915/display/intel_panel.c

## Purpose
This file handles fixed-panel mode selection, panel display mode validation, DRRS/VRR-aware timing adjustment, panel lifecycle registration, and follower notifications for eDP/DSI panels.

## Important APIs/Data Structures
Important APIs include `intel_panel_use_ssc()`, `intel_panel_preferred_fixed_mode()`, `intel_panel_fixed_mode()`, `intel_panel_compute_config()`, `intel_panel_get_modes()`, `intel_panel_add_edid_fixed_modes()`, `intel_panel_add_vbt_lfp_fixed_mode()`, `intel_panel_add_vbt_sdvo_fixed_mode()`, `intel_panel_add_encoder_fixed_mode()`, `intel_panel_init_alloc()`, `intel_panel_init()`, `intel_panel_register()`, `intel_panel_unregister()`, `intel_panel_prepare()`, and `intel_panel_unprepare()`. It works mostly through `struct intel_connector`, `struct intel_panel`, fixed mode lists, VBT panel data, and DRM panel/backlight objects.

## Control Flow
Initialization sets default VBT fields and initializes the fixed mode list, then panel init stores fixed EDID, initializes backlight hooks, and disables DRRS when no matching modes exist. Fixed modes are sourced from EDID, VBT, SDVO VBT, or current BIOS mode and moved into `panel.fixed_modes`. Mode compute picks a fixed mode closest to requested refresh, rejects non-VRR refresh mismatches beyond tolerance, copies the fixed timing, and optionally stretches vtotal for VRR. Registration creates backlight devices and, for DSI/eDP, allocates a DRM panel after connector `kdev` exists, then synchronizes already-enabled panels.

## Dependencies
The file depends on DRM EDID/mode helpers, DRM panel APIs, PWM/backlight support, Intel backlight, VBT panel data, display-driver access checks, quirks, DRRS, and VRR helpers.

## Integration Points
It is used by connector probe/get_modes/mode_valid/atomic check flows and by power sequencing code that calls prepare/unprepare around panel power transitions. It also feeds PCH reference clock code through `intel_panel_use_ssc()`.

## Risks
Mode selection must preserve user-visible refresh expectations while supporting VRR and DRRS. Moving probed modes into the fixed list transfers ownership, so cleanup must destroy remaining modes exactly once. Panel registration is delayed until `late_register`; missing `kdev` or fwnode can alter follower behavior.

## Test/Build Signals
Runtime signals include fixed-mode debug logs, DRRS type logs, panel registration logs, and panel prepare logs after inherited active state. Tests should cover EDID fixed mode import, VBT fallback, VRR refresh adjustment, DRRS downclock mode discovery, and eDP/DSI panel follower registration.
