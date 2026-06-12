# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/overlay-sysfs.c

## Purpose
This file exposes OMAP DSS overlay state and controls through per-overlay sysfs kobjects. It lets users inspect overlay name, manager, input/output geometry, position, enable state, alpha controls, and z-order, and mutate supported writable attributes.

## Important APIs/data structures
Public APIs are `dss_overlay_kobj_init()` and `dss_overlay_kobj_uninit()`. Internal callbacks operate on `struct omap_overlay` and `struct omap_overlay_info`. `struct overlay_attribute` maps sysfs attributes to overlay-specific show/store handlers. Attributes include `name`, `manager`, `input_size`, `screen_width`, `position`, `output_size`, `enabled`, `global_alpha`, `pre_mult_alpha`, and `zorder`.

## Control flow
Sysfs dispatch maps kobjects back to overlays and calls the matching show/store. Manager store finds a manager by name, obtains DISPC runtime, detaches from the old manager and applies it, attaches to the new manager and applies it, then drops runtime PM. Position/output-size/alpha/z-order stores read current overlay info, update fields, call `set_overlay_info()`, and apply the current manager if attached. Enabled store calls overlay enable/disable callbacks.

## Dependencies
The file depends on OMAP DSS overlay/manager callbacks, `dss.h`, `dss_features.h`, kobject/sysfs APIs, and DISPC runtime PM helpers. Capability checks use overlay caps such as `OMAP_DSS_OVL_CAP_GLOBAL_ALPHA`, `OMAP_DSS_OVL_CAP_PRE_MULT_ALPHA`, and `OMAP_DSS_OVL_CAP_ZORDER`.

## Integration points
`overlay.c` creates and destroys these kobjects during overlay array lifecycle. Sysfs writes call into lower-level overlay and manager callback implementations, so user space can trigger hardware apply paths.

## Risks
Some parsing uses `simple_strtoul()` with minimal delimiter validation for `x,y` style values. Manager reassignment can partially detach/attach if apply operations fail; rollback is limited. Capability-gated stores return `-ENODEV` on unsupported features. Kobject uninit does not clear the kobject memory, unlike manager sysfs uninit.

## Test/build signals
Build requires overlay callback fields and kobject APIs. Runtime signals include `overlayN` kobject creation, readable geometry/state attributes, successful manager reassignment only to known managers, and immediate apply after writable geometry/alpha/z-order changes. Invalid manager names, unsupported caps, and bad boolean/numeric input should return errors.
