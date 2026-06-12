# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-dsi-cm.c

## Purpose
This file implements a generic MIPI DSI command-mode panel for OMAP2 OMAPFB DSS. It manages DSI configuration, panel reset, DCS sleep/display commands, manual updates, tearing-effect synchronization, optional backlight via DCS, ULPS power saving, sysfs diagnostics, and memory reads.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream DSI source, timings, platform device, lock, optional backlight device, guard timing, reset and TE GPIOs, pin config, enabled/TE/ULPS state, virtual channel, delayed TE timeout work, and ULPS work. `dsicm_ops` provides connect, disconnect, enable, disable, update, sync, resolution, recommended bpp, TE control, and memory-read callbacks. Sysfs attributes expose DSI error count, hardware revision, ULPS state, and ULPS timeout.

## Control Flow
`dsicm_probe()` requires OF, allocates state, finds the upstream DSI source, initializes default 864x480 timing, registers the display, initializes locks/work, obtains reset and optional TE GPIOs, requests the TE IRQ when present, resets the panel, optionally registers a DCS backlight, and creates sysfs files. `dsicm_connect()` connects upstream DSI and allocates/maps a virtual channel. `dsicm_enable()` locks, bus-locks DSI, and calls `dsicm_power_on()`, which configures pins/DSI clocks, enables DSI, resets hardware, exits sleep, reads panel ID, sets brightness/control/pixel format/display on, configures TE, enables video output, and enters HS mode. Updates wake from ULPS, set a full-screen update window, and either wait for external TE IRQ or start DSI update immediately; bus unlock is deferred to the frame-done callback.

## Dependencies
The driver depends on OMAPDSS DSI operations, MIPI DCS command definitions, GPIO descriptors, IRQ handling, delayed work, backlight class support when selected, sysfs, and signal-aware memory-read loops.

## Integration Points
The OF compatible is `omapdss,panel-dsi-cm`. It registers as a manual-update DSI display with tear-elimination capability. OMAPFB callers use its update/sync/TE/memory-read operations through the OMAPDSS display driver interface.

## Risks
This file has complex locking because updates intentionally leave the DSI bus locked until frame-done or TE-timeout callbacks. Error paths must always unlock the bus. ULPS entry disables TE and IRQs, then re-enables them on exit, so ordering bugs can stall updates. The default timing is hard-coded rather than parsed from DT. The visible source contains duplicated statements and a duplicated mutex lock in `dsicm_get_te()`, which should be treated as a build/review signal in this tree.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_PANEL_DSI_CM` and depends on `BACKLIGHT_CLASS_DEVICE`. Runtime signals include panel revision logging, successful DSI virtual-channel allocation, sysfs attribute creation, manual update completion callbacks, TE IRQ behavior, ULPS sysfs transitions, and memory-read success.
