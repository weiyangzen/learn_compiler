# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/display-sysfs.c

## Purpose
This file exposes registered OMAP DSS displays through sysfs under the core DSS platform device. It provides common display attributes for name, enabled state, tear elimination, timings, rotation, mirroring, and WSS.

## Important APIs/Data Structures
- `struct display_attribute` wraps a sysfs `attribute` with display-specific show/store callbacks that receive `struct omap_dss_device *`.
- `DISPLAY_ATTR()` declares the supported attributes.
- `display_sysfs_attrs` and `ATTRIBUTE_GROUPS(display_sysfs)` define the default attribute group for each display kobject.
- `display_ktype` binds custom `sysfs_ops` to the embedded `omap_dss_device.kobj`.
- `display_init_sysfs()` and `display_uninit_sysfs()` create and remove per-display kobjects.

## Control Flow
`display_init_sysfs()` iterates all registered DSS displays with `for_each_dss_dev()`, initializes and adds a kobject named by each display alias under the core platform device kobject, and unwinds all display sysfs entries on failure. Show/store dispatchers recover the containing `omap_dss_device` from the kobject and the containing `display_attribute` from the sysfs attribute, then call the specific callback.

Stores parse text input, validate that the display driver supports the requested operation, and invoke driver callbacks. Enabling checks connection state and calls `driver->enable()` or `driver->disable()`. Timing writes accept PAL/NTSC shortcuts when VENC is enabled or parse `pixelclock,x/hfp/hbp/hsw,y/vfp/vbp/vsw`, validate via `check_timings()`, disable the display, set timings, and reenable it. Rotation, mirror, tear elimination, and WSS are passed through to optional display driver callbacks.

## Dependencies
- Linux sysfs, kobject, kstrtox, platform device, and module APIs.
- OMAP DSS display registry iteration and display driver callback contracts.
- Optional VENC timing constants when `CONFIG_FB_OMAP2_DSS_VENC` is enabled.

## Integration Points
- Called from `omapdss_compat_init()` after display registration and manager/overlay setup.
- Exposes panel driver callbacks from files such as the listed Sony and TPO panel drivers.
- Uses display aliases assigned by `omapdss_register_display()` in `display.c`.

## Risks
- Timing writes disable the display before applying new timings; if reenable fails, the display remains off and the previous timing state is not restored here.
- Store callbacks perform limited serialization; individual display drivers must handle their own locking and state safety.
- Unsupported driver operations return `-ENOENT`, which user space must handle.
- Kobject lifecycle is manual and zeroes the embedded kobject after `kobject_put()`, so double init/uninit ordering must stay correct.

## Test and Build Signals
- Build validation requires the compatibility sysfs file in the main DSS object and optional VENC timing parsing under VENC config.
- Runtime validation should confirm sysfs directories named `displayN` appear, attributes read correctly, and supported writes call panel callbacks.
- Failure tests should cover invalid bools, malformed timing strings, unsupported operations, disconnected displays, and timing check failures.
