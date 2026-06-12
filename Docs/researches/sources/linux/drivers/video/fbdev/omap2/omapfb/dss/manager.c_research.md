# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/manager.c

## Purpose
This file allocates and describes OMAP DSS overlay manager objects and provides common validation helpers for manager, timing, LCD config, z-order, and attached overlays.

## Important APIs/data structures
Public APIs include `dss_init_overlay_managers()`, `dss_init_overlay_managers_sysfs()`, `dss_uninit_overlay_managers()`, `dss_uninit_overlay_managers_sysfs()`, `omap_dss_get_num_overlay_managers()`, `omap_dss_get_overlay_manager()`, `dss_mgr_simple_check()`, `dss_mgr_check_timings()`, and `dss_mgr_check()`. Important state is `num_managers` and the dynamically allocated `managers` array of `struct omap_overlay_manager`.

## Control flow
Initialization queries feature data for manager count, allocates the array, assigns names/ids for `lcd`, `tv`, `lcd2`, and `lcd3`, fills supported display/output masks, and initializes each manager overlay list. Sysfs initialization creates per-manager kobjects. Validation first checks feature-specific alpha/transparency rules, then optional free z-order uniqueness, manager timings through DISPC, LCD clock/video-port config, and each attached overlay via `dss_ovl_check()`.

## Dependencies
The file depends on `dss.h`, `dss_features.h`, DISPC timing validation, overlay validation from `overlay.c`, and manager sysfs helpers. It exports accessors for other DSS and fbdev code.

## Integration points
Output drivers retrieve managers by channel id and connect outputs through the manager ops layer in `output.c`. Overlay objects are linked into manager overlay lists by lower-level DISPC/overlay code. Sysfs setup in this file delegates attribute behavior to `manager-sysfs.c`.

## Risks
Initialization uses `BUG_ON()` on allocation failure, which panics instead of failing gracefully. Manager naming/id assignment supports only the known first four manager indices. Z-order checking is O(n squared) over manager overlays but small in practice. LCD config validation ignores some interface pad-mode constraints until manager/display relationships can provide them.

## Test/build signals
Build requires DSS feature and overlay symbols. Runtime signals include expected manager count, valid names/channels for the SoC, sysfs `managerN` creation, successful `dss_mgr_check()` for supported overlay/timing configurations, and `-EINVAL` on invalid z-order, timing, LCD divider, video port width, or overlay placement.
