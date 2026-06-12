# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.c

## Purpose
This file selects and implements eDP backlight control over DP AUX for Intel display connectors. It supports two families: Intel's proprietary HDR/TCON AUX interface and the standard VESA eDP AUX backlight interface, with PWM fallback paths where the panel advertises mixed control.

## Important APIs and Data Structures
The exported entry point is `intel_dp_aux_init_backlight_funcs()`, which chooses an `intel_panel_bl_funcs` table for the connector. The Intel HDR table uses `intel_dp_aux_hdr_setup_backlight()`, `intel_dp_aux_hdr_enable_backlight()`, `intel_dp_aux_hdr_disable_backlight()`, `intel_dp_aux_hdr_set_backlight()`, and `intel_dp_aux_hdr_get_backlight()`. The VESA table mirrors those operations through `intel_dp_aux_vesa_*()` wrappers around DRM eDP backlight helpers.

State is stored in `connector->panel.backlight`, especially `panel->backlight.edp.intel_cap`, `panel->backlight.edp.vesa.info`, `min`, `max`, `level`, `enabled`, and `pwm_funcs`. The file defines Intel-private DPCD offsets such as `INTEL_EDP_HDR_TCON_CAP0`, `INTEL_EDP_HDR_GETSET_CTRL_PARAMS`, `INTEL_EDP_BRIGHTNESS_NITS_LSB`, and luminance/optimization registers.

## Control Flow
Initialization first checks `display->params.enable_dpcd_backlight` and VBT backlight type. If Intel probing is allowed, `intel_dp_aux_supports_hdr_backlight()` waits for source OUI, reads Intel TCON capabilities, validates nits control, and rejects non-forced operation when HDR static metadata is missing. If successful, it installs the HDR callback table.

If Intel probing is not used or fails, `intel_dp_aux_supports_vesa_backlight()` checks luminance-based support or standard AUX brightness support, including PWM bit-count capability sanity checks, and installs the VESA callback table. Setup initializes ranges from EDID luminance metadata when available, otherwise defaults to `0..512` for nits control.

Runtime enable/set paths decide whether to write brightness over AUX or PWM based on HDR mode and panel capability. HDR enable reads the current TCON control byte, writes requested brightness, updates tone/gamut/segmented-backlight bits, and writes content luminance metadata for HDR mode. VESA enable/set delegates DPCD brightness programming to DRM helpers and only uses PWM when AUX does not own enable or level control.

## Dependencies
The file depends on DRM DP AUX/DPCD helpers, DRM eDP backlight helpers, HDR metadata structures, i915 connector/panel/backlight state, and PWM backlight callbacks from `intel_backlight`. It also calls DP helpers from `intel_dp`, including `intel_dp_wait_source_oui()`, `intel_dp_in_hdr_mode()`, and `intel_dp_has_gamut_metadata_dip()`.

## Integration Points
The main integration point is the panel backlight function table used by generic i915 backlight code. It also consumes module parameter policy and VBT backlight type, writes panel luminance override data to Intel-private DPCD registers, and participates in HDR output configuration by synchronizing connector colorimetry and HDR metadata to the panel TCON.

## Risks
The largest compatibility risk is false panel advertising: many systems claim VESA support even when only Intel AUX control works, while some VBTs may claim Intel support incorrectly. The Intel path depends on HDR static metadata unless force-enabled, so missing EDID metadata can suppress a usable interface. AUX write/read failures can leave hardware in mixed PWM/AUX modes. PWM fallback must preserve correct inversion and min/max behavior, especially when AUX controls only enable or level.

## Test and Build Signals
Build coverage should catch callback signature drift and DPCD macro availability. Runtime signals are DRM KMS logs for selected interface, reported brightness range, AUX read/write errors, and whether brightness remains controllable in SDR and HDR modes. Useful tests include panels advertising Intel-only, VESA-only, mixed AUX/PWM, missing HDR metadata, and force modes via `i915.enable_dpcd_backlight`.
