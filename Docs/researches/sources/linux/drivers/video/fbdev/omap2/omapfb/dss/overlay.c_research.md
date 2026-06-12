# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/overlay.c

## Purpose
This file allocates and describes OMAP DSS overlay objects and provides common validation helpers for overlay capabilities, color modes, z-order, rotation type, bounds, and RGB replication needs.

## Important APIs/data structures
Public APIs include `omap_dss_get_num_overlays()`, `omap_dss_get_overlay()`, `dss_init_overlays()`, `dss_uninit_overlays()`, `dss_ovl_simple_check()`, `dss_ovl_check()`, and `dss_ovl_use_replication()`. Important state is `num_overlays` and the dynamically allocated `overlays` array of `struct omap_overlay`.

## Control flow
Initialization queries feature data for overlay count, allocates the array, assigns names/ids for `gfx`, `vid1`, `vid2`, and `vid3`, fills capability and supported color mode masks, and creates per-overlay sysfs kobjects. Teardown removes sysfs kobjects and frees the array. `dss_ovl_simple_check()` validates scaling support, supported color mode, z-order range, and rotation type. `dss_ovl_check()` derives output size and ensures the overlay rectangle fits within manager timings.

## Dependencies
The file depends on `dss.h`, `dss_features.h`, overlay sysfs helpers, and OMAP DSS public types. It is called by manager validation and fbdev overlay setup paths.

## Integration points
Managers hold lists of these overlay objects. Fbdev uses overlay callbacks to set overlay info and enable/disable planes. Sysfs kobjects created here expose overlay state to user space.

## Risks
Initialization uses `BUG_ON()` on allocation failure. Names/id assignment handles only the first four overlays. `dss_ovl_check()` does not call `dss_ovl_simple_check()` itself; callers must run the appropriate validation sequence. Replication logic is intentionally narrow for RGB12U/RGB16 on wider video ports.

## Test/build signals
Build requires DSS feature data and sysfs helper symbols. Runtime signals include expected overlay count/names/caps for the SoC, successful `overlayN` sysfs creation, validation failures for unsupported scaling/color/rotation/z-order, and bounds failures when overlay output extends past manager resolution.
