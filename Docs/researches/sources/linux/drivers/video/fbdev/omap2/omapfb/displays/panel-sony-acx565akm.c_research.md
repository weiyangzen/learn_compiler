# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-sony-acx565akm.c

## Purpose
This file implements the SPI control driver for Sony ACX565AKM-family LCD panels connected to OMAP DSS through an SDI video source. It exposes the panel as an `omap_dss_device`, manages panel detection, reset timing, sleep/display state sequencing, backlight brightness, and content-adaptive brightness control (CABC).

## Important APIs/Data Structures
- `struct panel_drv_data` is the driver-private state: embedded `omap_dss_device`, upstream SDI device pointer, reset GPIO, fixed timings, detected model/revision, CABC/backlight capabilities, SPI handle, mutex, and registered `backlight_device`.
- `acx565akm_transfer()`, `acx565akm_cmd()`, `acx565akm_write()`, and `acx565akm_read()` implement the MIPI-style 9-bit SPI command/data protocol, including the read dummy clock handling for multi-byte reads.
- `panel_detect()` reads `MIPID_CMD_READ_DISP_ID` and maps known IDs to ACX565AKM, L4F00311, LPH8923, or LS041Y3 behavior flags.
- `acx565akm_ops` provides the DSS display callbacks: connect/disconnect, enable/disable, timing set/get/check, and default resolution.
- `acx565akm_bl_ops` integrates with the Linux backlight subsystem and serializes brightness operations through the panel mutex.

## Control Flow
Probe requires a device-tree node, allocates `panel_drv_data`, finds the upstream DSS source from the first endpoint, gets the optional reset GPIO, releases reset, waits for the panel command window, checks whether firmware left the panel enabled, detects the display ID, registers a backlight device, adds CABC sysfs attributes if supported, initializes fixed 800x480 SDI timings, and registers the display with OMAP DSS.

Enabling first verifies DSS connection and current state, then locks the panel mutex. `acx565akm_panel_power_on()` programs SDI timings/datapairs, enables the upstream SDI output, waits for panel clocks and reset timing, sends sleep-out with a 120 ms guard, turns the display on, restores CABC mode, and reapplies backlight brightness. Disabling sends display-off and sleep-in, waits for frame/reset timing requirements, asserts reset according to the legacy DT polarity comment, and disables SDI.

Sysfs CABC writes parse named modes (`off`, `ui`, `still-image`, `moving-image`), reject unsupported modes on panels without CABC, and call `set_cabc_mode()` under the same mutex used by power and backlight updates. Removal unregisters CABC/backlight, unregisters the DSS display, disables and disconnects the panel, and drops the upstream DSS device reference.

## Dependencies
- Linux SPI, GPIO descriptor, backlight, delay, jiffies, scheduler, module, and OF APIs.
- OMAP DSS public API from `<video/omapfb_dss.h>`, especially `struct omap_dss_device`, SDI ops, display registration, state helpers, and timing structures.
- Hardware-specific MIPI display command values and reset/sleep timing rules encoded directly in this file.

## Integration Points
- Consumed by the SPI core via `module_spi_driver(acx565akm_driver)` and OF compatible `omapdss,sony,acx565akm`.
- Presents an SDI display to the OMAP DSS display registry through `omapdss_register_display()`.
- Delegates video transport setup to the upstream device's `in->ops.sdi` callbacks.
- Provides a `backlight_device` named `acx565akm` and optional CABC attributes on that backlight device's kobject.

## Risks
- `acx565akm_transfer()` logs SPI failures but does not return them, so many command path failures are not propagated except where later operations infer failure.
- The reset GPIO polarity handling preserves legacy DTS behavior; fixing DTS polarity without matching driver changes could invert reset behavior.
- Backlight and CABC register reads/writes depend on panel capability detection; an unexpected display ID disables probing.
- Sleep-in/out timing is guarded with jiffies and blocking sleeps, so misuse from atomic context would be unsafe.
- `remove()` unconditionally removes the CABC sysfs group even though it is only created for CABC-capable panels.

## Test and Build Signals
- Build coverage comes from compiling this SPI panel driver with OMAP fbdev DSS support and the driver selected by the display panel build rules.
- Runtime success signals are successful SPI probe, display ID log, backlight registration, `omapdss_register_display()` success, and enable/disable paths completing without upstream SDI errors.
- Functional validation should exercise bootloader-enabled and cold-reset panels, sysfs CABC mode changes, backlight brightness reads/writes, suspend-like disable/enable cycles, and removal ordering.
