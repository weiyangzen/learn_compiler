# Research: sources/linux/drivers/gpu/drm/gma500/oaktrail_hdmi.c

## Purpose
Implements Oaktrail HDMI connector/encoder setup, HDMI-specific CRTC mode programming and DPMS, audio toggling, hardware reset, EDID mode reporting, PCI controller setup, teardown, and register save/restore.

## Important APIs/Data Structures
Public APIs are `oaktrail_hdmi_setup()`, `oaktrail_hdmi_teardown()`, `oaktrail_hdmi_init()`, `oaktrail_hdmi_save()`, `oaktrail_hdmi_restore()`, `oaktrail_crtc_hdmi_mode_set()`, and `oaktrail_crtc_hdmi_dpms()`. Internal clock structures are `oaktrail_hdmi_limit` and `oaktrail_hdmi_clock`.

## Control Flow
Setup finds the HDMI PCI function, enables it, maps MMIO BAR0, initializes HDMI I2C, stores `dev_priv->hdmi_priv`, and disables audio. Connector init allocates GMA encoder/connector wrappers and registers a DVID connector. Mode set powers hardware, disables/reset DPLL, resets the HDMI controller through SCU IPC MMIO, computes DPLL divisors, writes local and PCH pipe timings, sets plane state, and enables pipe B. Mode enumeration uses a hardcoded raw EDID.

## Dependencies
Depends on DRM connector/encoder helpers, EDID helpers, PCI APIs, HDMI I2C init from `oaktrail_hdmi_i2c.c`, and register macros from `psb_drv.h`.

## Integration Points
Called from Oaktrail chip setup/output init and Oaktrail CRTC helper delegation. Save/restore is invoked by Oaktrail display suspend/resume.

## Risks
Hardcoded EDID bypasses real sink capabilities. SCU IPC and HDMI MMIO magic constants are platform-specific. `oaktrail_hdmi_destroy()` is empty, so connector allocations are not freed there.

## Test/Build Signals
Runtime signals are HDMI hardware present log, HPD detection through `HDMI_HSR`, successful pipe B mode set, and restored HDMI output after suspend/resume.
