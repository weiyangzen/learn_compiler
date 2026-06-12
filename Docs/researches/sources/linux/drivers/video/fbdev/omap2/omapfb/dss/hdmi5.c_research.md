# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi5.c

## Purpose
This file is the OMAP5/DRA7 HDMI platform and component driver. It owns the global `struct omap_hdmi hdmi`, wires HDMI output operations into OMAP DSS, sequences power/runtime PM/regulator/PLL/PHY/WP/core setup, handles cable connect/disconnect interrupts, exposes EDID and timing operations, and registers the HDMI audio platform device.

## Important APIs/data structures
Public driver entry points are `hdmi5_init_platform_driver()` and `hdmi5_uninit_platform_driver()`. Core DSS-facing operations are collected in `struct omapdss_hdmi_ops hdmi_ops`, with connect, disconnect, enable, disable, timing, EDID, infoframe, and HDMI/DVI mode callbacks. Audio integration uses `struct omap_hdmi_audio_ops hdmi_audio_ops` and `struct omap_hdmi_audio_pdata`. Internal state lives in the global `hdmi` object, including `wp`, `pll`, `phy`, `core`, `output`, locks, audio flags, cached config, regulator, and platform devices.

## Control flow
Probe adds the component; bind stores driver data, initializes locks, parses DT lane data, initializes WP/PLL/PHY/core resources, requests the HDMI IRQ, enables runtime PM, registers the DSS output, registers audio, and creates a debugfs dump file. Enable calls `hdmi_power_on_full()`: enable VDDA and runtime PM, select the HDMI clock source, compute and program the HDMI PLL, configure the PHY, power the PHY to LDOON, call `hdmi5_configure()`, set manager timings, start WP video, enable the manager, then enable connect/disconnect IRQs. Disable reverses that sequence.

EDID reading powers the core if needed, forces WP no-idle during the transaction, calls `hdmi5_read_edid()`, then restores idle mode. Audio startup/config/start/stop are guarded by HDMI mode and display-enabled checks; start/stop uses a spinlock around playback flags and wrapper audio enable/core-request bits.

## Dependencies
This file depends on `hdmi5_core.h`, `dss.h`, `dss_features.h`, Linux component, PM runtime, regulators, IRQs, OF graph parsing, and `sound/omap-hdmi-audio.h`. It calls helpers from `hdmi_wp.c`, `hdmi_pll.c`, `hdmi_phy.c`, `hdmi_common.c`, `output.c`, and manager/DISPC code.

## Integration points
It registers an `omap_dss_device` named `hdmi.0` with output id `OMAP_DSS_OUTPUT_HDMI` and display type `OMAP_DISPLAY_TYPE_HDMI`. It connects to a manager for `OMAP_DSS_CHANNEL_DIGIT`, registers the separate `omap-hdmi-audio` platform device with DMA address from the WP block, and participates in component master binding. Debugfs `"hdmi"` calls dumps for WP, PLL, PHY, and core.

## Risks
The driver uses one global instance, so multiple HDMI instances are not supported. Error paths in `hdmi_power_on_full()` collapse several failures to `-EIO`, which can hide the exact source. IRQ handling works around simultaneous connect/disconnect by forcing PHY RX detect; mistakes here can lose hotplug state. Audio state crosses mutex and spinlock domains and depends on `audio_abort_cb` being available after restoration failures. EDID uses `BUG_ON()` if runtime resume fails inside `read_edid()`.

## Test/build signals
Build requires OMAP DSS, component framework, OF, PM runtime, regulator, and OMAP HDMI audio support. Runtime signals include successful component bind, `"hdmi.0"` output registration, IRQ request, audio platform-device registration, debugfs dumps, EDID reads, hotplug IRQ behavior, display enable/disable, and HDMI audio playback after mode enable. Logs mention PLL/PHY/config failures and audio registration/config restore failures.
