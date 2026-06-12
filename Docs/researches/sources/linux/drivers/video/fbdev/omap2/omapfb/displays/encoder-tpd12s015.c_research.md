# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/encoder-tpd12s015.c

## Purpose
This file implements the TPD12S015 HDMI ESD protection and level shifter as an OMAPDSS HDMI output. It forwards HDMI operations to an upstream HDMI source while controlling charge-pump/hotplug and level-shifter GPIOs.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in` device, GPIOs for `ct_cp_hpd`, `ls_oe`, and HPD, plus timings. `tpd_hdmi_ops` provides HDMI connect/disconnect, enable/disable, timings, EDID, detect, infoframe, and HDMI mode callbacks.

## Control Flow
`tpd_probe()` allocates state, finds the upstream OF source, obtains three indexed GPIOs, fills `dssdev` as HDMI input/output, and registers the output. Connect delegates upstream, links destination pointers, enables the charge pump/HPD GPIO, and waits 300 microseconds. EDID reads require HPD high, enable `ls_oe`, read upstream EDID, then disable `ls_oe`. Enable applies timings and enables upstream HDMI.

## Dependencies
The driver depends on GPIO descriptors, platform/OF support, completion/delay headers, and OMAPDSS HDMI operations. It is selected by `CONFIG_FB_OMAP2_ENCODER_TPD12S015`.

## Integration Points
The OF compatible is `omapdss,ti,tpd12s015`. It sits between an upstream HDMI source and downstream HDMI connector, exposing `ops.hdmi` for the connector to use.

## Risks
GPIO lookup uses unnamed indexed descriptors, so DTS ordering is critical. `tpd_disconnect()` calls `gpiod_set_value_cansleep()` on `ct_cp_hpd_gpio` without checking for null, while probe allows the first two GPIOs to be optional. EDID access depends on HPD and level-shifter sequencing.

## Test/Build Signals
Runtime signals include output registration, HPD detection, successful EDID reads only when HPD is asserted, and correct GPIO transitions during connect/disconnect. Build should compile when the TPD12S015 Kconfig symbol is enabled.
