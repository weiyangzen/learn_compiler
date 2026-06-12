# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/output.c

## Purpose
This file implements shared DSS output initialization/cleanup and manager-operation wrappers. It connects an internal DSS output bridge to a downstream panel or bridge from device tree and forwards output manager requests into omap CRTC/DISPC manager operations.

## Important APIs/Data Structures
Public APIs are `omapdss_device_init_output()`, `omapdss_device_cleanup_output()`, `dss_mgr_set_timings()`, `dss_mgr_set_lcd_config()`, `dss_mgr_enable()`, `dss_mgr_disable()`, `dss_mgr_start_update()`, `dss_mgr_register_framedone_handler()`, and `dss_mgr_unregister_framedone_handler()`. Important fields in `struct omap_dss_device` are `dev`, `of_port`, `bridge`, `next_bridge`, `panel`, `dss`, and `dispc_channel`.

## Control Flow
Output initialization resolves the remote endpoint node for `out->of_port`, tries to find a DRM bridge or panel, wraps a panel in a panel bridge if needed, optionally inserts the local bridge before the downstream bridge, and returns `-EPROBE_DEFER` when no sink bridge is ready. Cleanup removes a panel bridge when one was created. Manager wrappers call the corresponding `omap_crtc_dss_*` functions through `dssdev->dss->mgr_ops_priv` and the output's DISPC channel.

## Dependencies
The file depends on Linux OF graph helpers, DRM bridge/panel APIs, `dss.h`, and `omapdss.h`. It assumes CRTC manager operations are implemented by omapdrm and stored in `dss->mgr_ops_priv`.

## Integration Points
HDMI, SDI, and VENC call `omapdss_device_init_output()` before registering outputs and use the `dss_mgr_*` helpers from bridge enable/mode-set paths. `omap_drv.c` later connects registered DSS devices into DRM pipelines.

## Risks
Device-tree graph resolution and probe deferral are central: a missing or late downstream bridge will defer output init. The local-bridge insertion rewrites `out->bridge` and `out->next_bridge`, so cleanup must remove the correct bridge. Manager wrappers assume `dssdev->dss` and `mgr_ops_priv` are valid after component binding.

## Test/Build Signals
Build signals include DRM bridge/panel API compatibility. Runtime signals include successful bridge chaining, panel-bridge creation/removal, clean probe deferral for unavailable sinks, and working manager timing/enable/framedone calls from output drivers.
