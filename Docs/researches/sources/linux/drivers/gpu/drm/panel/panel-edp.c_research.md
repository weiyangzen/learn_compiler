# Research: sources/linux/drivers/gpu/drm/panel/panel-edp.c

## Purpose

This file implements the generic DRM driver for simple eDP panels. It supports both legacy platform-device panels with hard-coded descriptors and DP AUX endpoint panels that can be identified through EDID, manages eDP power sequencing and HPD waits, exposes modes from EDID or fixed descriptors, supports debugfs detection reporting, and optionally creates an AUX backlight.

## Important APIs/Data Structures

- `struct panel_delay` models eDP sequencing constraints such as HPD reliable/absent delays, powered-on-to-enable, prepare-to-enable, enable, disable, and unprepare delays.
- `struct panel_desc` describes hard-coded panels with fixed `drm_display_mode` arrays or `display_timing` arrays, bpc, physical size, and delay data.
- `struct edp_panel_entry` maps EDID identities to delay data and optional EDID mode overrides.
- `struct panel_edp` is runtime state: embedded `drm_panel`, HPD policy, timestamps, descriptor, power regulator, DDC/AUX handles, enable/HPD GPIOs, detected EDID panel, cached EDID, optional override mode, and orientation.
- `platform_of_match[]` contains legacy compatibles and reserves `edp-panel` for AUX-bus probing.
- `edp_panels[]` is the EDID panel ID database used by generic `edp-panel` probing.

## Control Flow

- `panel_edp_init()` registers both the platform driver and the DP AUX endpoint driver; exit unregisters both in reverse order.
- Platform probe skips the generic `edp-panel` entry and calls `panel_edp_probe()` with a hard-coded descriptor. AUX endpoint probe allows the generic entry and passes the AUX object.
- `panel_edp_probe()` allocates state, reads `no-hpd`, HPD GPIO, power regulator, optional enable GPIO, orientation, DDC source, and optional DT timing override; then sets up runtime PM, optionally performs generic EDID detection, registers an AUX backlight if no panel backlight exists, and adds the DRM panel.
- Runtime PM resume calls `panel_edp_prepare_once()` up to five times on HPD timeout. The prepare sequence waits for prior unprepare delay, enables the regulator, asserts enable GPIO, powers DPCD via AUX, waits for HPD reliability/absence, polls HPD GPIO or AUX HPD when available, and records timestamps.
- Runtime PM suspend powers DPCD off, deasserts enable, disables the regulator, and records unprepare time.
- DRM `.prepare` and `.unprepare` are thin runtime-PM get/put wrappers. `.enable` enforces enable, prepare-to-enable, and powered-on-to-enable delays. `.disable` applies the descriptor disable delay.
- `panel_edp_get_modes()` reads EDID over DDC when available, applies detected-panel override modes when required, falls back to hard-coded modes/timings, updates display info, and sets connector orientation.
- Remove removes the panel, shuts it down, disables runtime PM, releases non-AUX DDC adapters, and frees cached EDID.

## Dependencies

- DRM panel, CRTC mode, EDID, DP helper, and DP AUX bus APIs provide mode handling, EDID parsing, DPCD power control, AUX endpoint registration, and AUX backlight integration.
- Linux runtime PM is central to powering panels briefly for EDID detection and for normal prepare/unprepare.
- GPIO descriptor APIs manage optional enable and HPD GPIOs.
- Regulator APIs manage the `power` supply.
- OF display timing APIs parse optional `panel-timing` overrides.
- Debugfs exposes the `detected_panel` file through the panel debugfs hook.

## Integration Points

- Device tree can instantiate either legacy fixed compatibles or a generic `edp-panel` on an AUX bus.
- DDC can come from an explicit `ddc-i2c-bus` phandle or from the DP AUX adapter.
- Generic EDID detection maps panel IDs to delay tables in `edp_panels[]`; unknown panels fall back to conservative timings and mark `detected_panel` as an error pointer.
- Modes can come from EDID, EDID override entries, hard-coded fixed modes, hard-coded timing ranges, or a validated DT `panel-timing` override.
- Backlight control can be supplied by a DT backlight or registered through DP AUX if available.

## Risks

- Power sequencing is timestamp-driven across runtime PM boundaries; incorrect delay data can cause intermittent blank panels or HPD timeouts.
- Unknown generic panels intentionally use conservative timings and emit warnings, which is safer but may slow enable paths and hide the need for a proper EDID table entry.
- `panel_edp_shutdown()` manually disables/unprepares as a compatibility workaround for modeset drivers; new drivers should not copy this pattern.
- EDID and hard-coded mode paths deliberately avoid multiple preferred modes; changes to fallback order can alter userspace-visible mode selection.
- HPD behavior differs across `no-hpd`, HPD GPIO, AUX `wait_hpd_asserted`, and absent-delay configurations, so board descriptions must be accurate.

## Test/Build Signals

- Build signal: successful compilation with both `panel-edp` platform and `panel-simple-dp-aux` AUX endpoint drivers registered.
- Probe signal: regulator, optional GPIOs, orientation, DDC/AUX source, runtime PM setup, EDID detection if generic, optional AUX backlight, and panel add all succeed.
- Runtime signal: `detected_panel` debugfs reports `HARDCODED`, a panel name, or `UNKNOWN`; connector modes come from the expected EDID/fixed/timing path.
- Failure signals include HPD timeout after five prepare tries, inability to read EDID for generic panels, DDC adapter probe deferral, missing power regulator, or warnings about invalid bpc and rejected timing overrides.
