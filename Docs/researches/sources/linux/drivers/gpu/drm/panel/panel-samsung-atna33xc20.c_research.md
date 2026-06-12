# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-atna33xc20.c

## Purpose
This file implements a DRM eDP panel driver for the Samsung ATNA33XC20. It is not a simple fixed-mode panel: it uses DP AUX for EDID/backlight, runtime PM for power management, HPD waiting, and special EL_ON3 timing requirements.

## Important APIs/Data Structures
`struct atana33xc20_panel` embeds `drm_panel` state and tracks HPD policy, power regulator, enable GPIO, DP AUX pointer, cached `drm_edid`, and timestamps for required delays. `atana33xc20_funcs` defines the DRM panel callbacks. `atana33xc20_pm_ops` maps runtime suspend/resume and system sleep into the power sequence.

## Control Flow
Probe allocates the panel, stores the DP AUX endpoint, gets the `power` regulator and `enable` GPIO, optionally gets an HPD GPIO unless `no-hpd` is set, enables runtime PM with autosuspend, registers DP AUX backlight, and adds the panel. Runtime resume enforces 500 ms off-time, enables the supply, marks the AUX DPCD powered, and waits for HPD using GPIO, controller callback, or a fixed delay for `no-hpd`. `enable()` waits 400 ms after power-on before asserting EL_ON3. `disable()` drops EL_ON3 and records the time. Runtime suspend waits 150 ms after EL_ON3 off before powering down.

## Dependencies
The driver depends on DP AUX bus helpers, DP DPCD helpers, DRM EDID helpers, runtime PM, regulator and GPIO APIs, and backlight integration via `drm_panel_dp_aux_backlight()`.

## Integration Points
It binds to `samsung,atna33xc20` as a `dp_aux_ep_driver`, not a DSI/SPI driver. `get_modes()` powers the panel via runtime PM, reads EDID over AUX DDC, updates the connector, adds EDID modes, then autosuspends.

## Risks
Timing violations are the main risk: EL_ON3 requires power cycling before re-enable, and suspend/resume enforce spec delays using stored timestamps. HPD handling has multiple board-dependent paths. Backlight registration is non-fatal, so a panel may work without brightness control.

## Test/Build Signals
Build requires DRM DP AUX bus and EDID support. Runtime signals include HPD assertion within 200 ms, EDID modes appearing, DP AUX backlight registration or a warning, correct runtime PM autosuspend/resume behavior, and no warning from enabling while `el3_was_on` remains true.
