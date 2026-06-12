# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi5.c

## Purpose
This file is the OMAP5/DRA7 HDMI platform and DRM bridge driver. It coordinates runtime PM, regulator power, wrapper/PHY/PLL/core setup, IRQ handling, EDID reads, bridge enable/disable, audio platform registration, debugfs register dumping, and component binding to the DSS master.

## Important APIs/Data Structures
The central object is `struct omap_hdmi`, allocated through `devm_drm_bridge_alloc()` with its embedded `drm_bridge`. It owns `hdmi_wp_data`, `hdmi_phy_data`, `hdmi_pll_data`, `hdmi_core_data`, `hdmi_config`, audio state, locks, the output `omap_dss_device`, and the VDDA regulator. Important functions include `hdmi_power_on_core()`, `hdmi_power_on_full()`, `hdmi_power_off_full()`, the `hdmi5_bridge_funcs`, audio callbacks in `hdmi_audio_ops`, `hdmi5_bind()/hdmi5_unbind()`, `hdmi5_probe()`, and `omapdss_hdmi5hw_driver`.

## Control Flow
Probe allocates the bridge/private state, parses optional lane data, maps wrapper/PHY/core resources, requests the HDMI IRQ, gets `vdda`, enables runtime PM, initializes the DSS output/bridge, and registers as a component. Bind initializes/registers the HDMI PLL, registers the HDMI audio child platform device, and creates debugfs. During a modeset, bridge `mode_set` stores adjusted timings and sets TV pclk; atomic enable selects HDMI or DVI mode from connector info, optionally builds an AVI infoframe, powers on the full pipeline, restores cached audio configuration, and starts audio if playback is active. Full power-on enables VDDA/runtime PM, selects the HDMI clock source, calculates/configures the PLL, configures the PHY, powers PHY to LDOON, programs the HDMI5 core and wrapper, enables the DSS manager, starts wrapper video, and enables connect/disconnect IRQs. Disable reverses the path.

## Dependencies
This file depends on DRM bridge/atomic/EDID helpers, Linux component framework, runtime PM, regulator, platform IRQ/resource APIs, `omap-hdmi-audio`, and the local DSS/HDMI helpers: `hdmi5_core.h`, `hdmi_wp.c`, `hdmi_phy.c`, `hdmi_pll.c`, `hdmi_common.c`, `omapdss.h`, and `dss.h`.

## Integration Points
It registers a DRM bridge with EDID support and type `DRM_MODE_CONNECTOR_HDMIA`, an `omap_dss_device` output on `OMAP_DSS_CHANNEL_DIGIT`, a component that binds to the DSS master, and a child `omap-hdmi-audio` platform device. It calls DSS manager operations through `dss_mgr_enable()/disable()`, uses DISPC through `dispc_set_tv_pclk()`, exposes debugfs through `dss_debugfs_create_file()`, and supplies EDID through `drm_edid_read_custom()`.

## Risks
Power sequencing is sensitive: regulator, runtime PM, DSS clock source, PLL, PHY, core, manager, and video start must unwind correctly on failure. The IRQ handler handles simultaneous connect/disconnect with a PHY reset workaround and manipulates RX detect lines directly, so regressions can affect hotplug behavior. EDID reads temporarily force no-idle mode and BUG on runtime PM failure. Audio state spans mutex and spinlock domains, and failed audio restore calls an abort callback. The driver returns `-EIO` for several full power-on failures, which can hide the original cause.

## Test/Build Signals
Build signals are successful compilation with OMAP DRM, HDMI5 core, audio, component, and bridge APIs. Runtime signals include probe/bind success on `ti,omap5-hdmi` or `ti,dra7-hdmi`, readable HDMI EDID, successful atomic modesets, hotplug IRQ behavior, stable debugfs register dumps, and HDMI audio configuration/start/stop without abort callbacks.
