# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/manager-sysfs.c

## Purpose
This file exposes OMAP DSS overlay manager state and controls through sysfs kobjects. It lets users inspect manager names/display connections and mutate display attachment, default color, transparency keying, alpha blending, and CPR color processing coefficients.

## Important APIs/data structures
Public APIs are `dss_manager_kobj_init()` and `dss_manager_kobj_uninit()`. Internal show/store functions operate on `struct omap_overlay_manager` and `struct omap_overlay_manager_info`. `struct manager_attribute` wraps sysfs attributes with manager-specific callbacks. Attribute entries include `name`, `display`, `default_color`, `trans_key_type`, `trans_key_value`, `trans_key_enabled`, `alpha_blending_enabled`, `cpr_enable`, and `cpr_coef`.

## Control flow
Sysfs show/store dispatch uses `container_of()` from kobject to manager and from attribute to `manager_attribute`. Display store resolves a display by name, validates that the new display is disconnected/disabled, disconnects any disabled old display, connects the new display through its driver, verifies it attached to this manager, and applies manager configuration. Other stores read manager info, update one field, call `set_manager_info()`, and then `apply()`. CPR coefficient store parses nine signed values and checks the documented `-512..511` range.

## Dependencies
The file depends on `dss.h`, `dss_features.h`, sysfs/kobject APIs, kstrtox helpers, and DSS device lookup helpers such as `omap_dss_find_device()`. Feature gates use `FEAT_ALPHA_FIXED_ZORDER` and `FEAT_CPR`.

## Integration points
`manager.c` calls `dss_manager_kobj_init()` for each allocated manager and `dss_manager_kobj_uninit()` during teardown. The display attribute invokes display driver `connect()`/`disconnect()` callbacks and manager `apply()`, making sysfs writes an integration point between user space, display devices, and DISPC configuration.

## Risks
Sysfs writes can rewire display-manager relationships and apply hardware configuration, so state checks must remain strict. `manager_display_show()` does not put a returned device if `get_device()` increments references; correctness depends on the manager callback contract. Feature checks return `-ENODEV` for unsupported alpha/CPR paths. The display connection path has several partial-failure cases where driver callbacks must leave manager state coherent.

## Test/build signals
Build requires manager callback fields in `struct omap_overlay_manager`. Runtime signals include creation of `managerN` kobjects under the DSS device, readable attributes, successful display reassignment only when displays are disabled, and immediate apply of color/transparency/CPR changes. Failure signals include `-EINVAL` for invalid display names or CPR ranges and `-ENODEV` for unsupported feature attributes.
