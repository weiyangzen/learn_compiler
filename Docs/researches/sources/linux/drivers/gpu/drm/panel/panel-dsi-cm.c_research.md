# Research: sources/linux/drivers/gpu/drm/panel/panel-dsi-cm.c

## Purpose

This file implements a generic DRM panel driver for DSI command-mode panels originally used by TPO Taal, Nokia Himalaya, and Motorola Droid 4 panel compatibles. It handles DCS power sequencing, panel ID reads, command-mode update-window setup, internal or external backlight control, sysfs diagnostics, and fixed mode generation from per-compatible panel data.

## Important APIs/Data Structures

- `struct dsic_panel_data` is immutable per-compatible data: resolution, refresh, physical size, maximum HS/LP DSI rates, and tear-effect support.
- `struct panel_drv_data` is runtime state: DSI device, DRM panel, generated mode, mutex, optional native/external backlight devices, hardware sleep guard timing, reset GPIO, two regulators, and enabled/intro flags.
- DCS ID helpers use `DCS_GET_ID1`, `DCS_GET_ID2`, and `DCS_GET_ID3`.
- `dsicm_bl_ops` implements a raw backlight whose brightness is sent through `MIPI_DCS_SET_DISPLAY_BRIGHTNESS` while enabled.
- Sysfs attributes `num_dsi_errors` and `hw_revision` read DSI error count and panel ID while the panel is enabled.
- `dsicm_panel_funcs` provides prepare, enable, disable, unprepare, and get-modes callbacks.

## Control Flow

- Probe allocates panel state, fetches the match data, parses device tree resources in `dsicm_probe_of()`, initializes the mutex, resets hardware, optionally registers a native DSI backlight, creates the sysfs attribute group, configures two-lane RGB888 command-mode DSI rates/flags, adds the panel, and attaches to the DSI host.
- `dsicm_probe_of()` gets the reset GPIO, constructs a simple fixed mode from x/y/refresh data, obtains `vpnl` and `vddi` regulators, and chooses between an external DT backlight and native DSI backlight.
- `dsicm_prepare()` only enables the two regulators.
- `dsicm_enable()` locks state, calls `dsicm_power_on()`, unlocks, then enables the selected backlight.
- `dsicm_power_on()` resets hardware, enters low-power mode, exits sleep with guard timing, reads panel ID, sets brightness/control-display/pixel-format/update-window, turns display on, optionally enables TE, waits 100 ms, marks the panel enabled, prints revision once, and clears low-power mode.
- `dsicm_disable()` disables backlight first, locks, calls `dsicm_power_off()`, and unlocks. `dsicm_power_off()` sends display-off and sleep-in, marks disabled, and hardware-resets on DCS error.
- `dsicm_unprepare()` disables the regulator bulk array.

## Dependencies

- DRM connector, panel, mode, and MIPI-DSI APIs provide panel registration, mode publication, DCS read/write helpers, and DSI attach/detach.
- Linux backlight APIs support both native raw DSI backlight registration and external DT backlight references.
- Linux regulator bulk APIs manage `vpnl` and `vddi`; GPIO APIs manage reset.
- Sysfs exposes runtime diagnostic attributes through the device kobject.
- The driver depends on jiffies/scheduler delay helpers for the sleep-in/sleep-out hardware guard.

## Integration Points

- Compatible-specific panel data is selected from `dsicm_of_match`: `tpo,taal`, `nokia,himalaya`, and `motorola,droid4-panel`.
- DSI host integration uses two lanes, RGB888, non-continuous clock, no EOT packet, and compatible-provided max HS/LP rates.
- Backlight integration can be external through `devm_of_find_backlight()` or internal through the registered raw backlight device.
- Userspace and debugging tools can read `num_dsi_errors` and `hw_revision`, but only while the panel is enabled.
- TE support is conditional and only enabled for panel data with `te_support = true`.

## Risks

- The hardware guard uses jiffies subtraction and assumes callers obey the sleep-in/out flow; bypassing helpers can violate panel timing.
- Sysfs diagnostic reads return `-ENODEV` while disabled, which is intentional but can surprise tooling.
- `dsicm_power_on()` performs many DCS operations; any failure triggers a hardware reset but not regulator rollback from the enable path.
- The generated mode has equal display/sync/total dimensions, so it represents command-mode requirements rather than a normal video timing model.
- The OF match entry for `nokia,himalaya` uses positional `.data` initialization style; future edits should preserve the intended match data.

## Test/Build Signals

- Build signal: successful module build with OF table entries for the three compatibles and a `panel-dsi-cm` MIPI-DSI driver.
- Probe signal: reset GPIO, `vpnl`/`vddi` regulators, backlight choice, sysfs group creation, panel add, and DSI attach all succeed.
- Runtime signal: enable logs the panel revision once, exposes one preferred mode, and DCS sysfs reads work while enabled.
- Failure signals include DSI ID read failures, DCS error count read failures, sysfs group creation failure, DSI attach failure, and hardware reset messages during power-on/off.
