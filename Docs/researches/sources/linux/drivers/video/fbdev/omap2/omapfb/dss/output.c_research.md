# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/output.c

## Purpose
This file manages registered OMAP DSS output devices and provides the indirection layer for manager operations. It tracks outputs in a global list, connects/disconnects outputs to display devices, finds outputs by id/name/DT port/display chain, and forwards manager operations to installed `dss_mgr_ops`.

## Important APIs/data structures
Output APIs include `omapdss_output_set_device()`, `omapdss_output_unset_device()`, `omapdss_register_output()`, `omapdss_unregister_output()`, `omap_dss_get_output()`, `omap_dss_find_output()`, `omap_dss_find_output_by_port_node()`, `omapdss_find_output_from_display()`, and `omapdss_find_mgr_from_display()`. Manager operation APIs include `dss_install_mgr_ops()`, `dss_uninstall_mgr_ops()`, `dss_mgr_connect()`, `dss_mgr_disconnect()`, `dss_mgr_set_timings()`, `dss_mgr_set_lcd_config()`, `dss_mgr_enable()`, `dss_mgr_disable()`, `dss_mgr_start_update()`, and framedone handler registration helpers.

## Control flow
Output connection acquires `output_lock`, rejects already connected outputs and type mismatches, then links `out->dst` and `dssdev->src`. Unset requires an existing destination and a disabled display before clearing links. Find helpers iterate `output_list`, sometimes taking a device reference with `omap_dss_get_device()`. Manager ops installation accepts only one ops table; wrapper calls directly dereference that table to invoke hardware-specific manager behavior.

## Dependencies
The file depends on OMAP DSS device structures, Linux lists/mutexes, OF helpers for port lookup, and manager ops supplied by another DSS component. It exports most symbols for panel/output/fbdev users.

## Integration points
HDMI, VENC, SDI, and other output drivers register their `omap_dss_device` outputs here. Display drivers connect through these output APIs. fbdev ioctl and output drivers use `omapdss_find_mgr_from_display()` and `dss_mgr_*()` wrappers to operate on DISPC managers without depending on the concrete manager implementation.

## Risks
`omapdss_register_output()` and unregister do not hold `output_lock`, so callers must register during controlled driver lifecycle phases. Manager wrapper calls assume `dss_mgr_ops` is installed and valid; no null checks protect early/late misuse. `omapdss_output_unset_device()` refuses enabled displays, so disconnect flows must disable first. Reference ownership differs across find helpers and must be respected by callers.

## Test/build signals
Build requires `struct omap_dss_device`, `struct omap_overlay_manager`, and `struct dss_mgr_ops` declarations. Runtime signals include output registration for each output driver, successful type-checked display/output connection, correct DT port lookup, valid manager discovery from display chains, and manager ops installed before output enable paths execute.
