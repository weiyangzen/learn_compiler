# Research: sources/linux/drivers/video/fbdev/omap/omapfb_main.c

## Purpose
This is the central legacy OMAP framebuffer driver. It binds the platform device, waits for a registered LCD panel, selects an LCD controller, initializes framebuffer memory and `fb_info`, implements fbdev callbacks and OMAPFB ioctls, exposes sysfs attributes, and manages suspend/resume.

## Important APIs/Data Structures
Global defaults include module parameters for acceleration, vram, virtual resolution, rotation, mirror, and manual update. `ctrls[]` lists available controllers, including `omap1_int_ctrl` and optionally `hwa742_ctrl`. `omapfb_ops` provides fbdev operations. Notifier support uses `blocking_notifier_head omapfb_client_list[]`. The driver exports `omapfb_register_panel()`, `omapfb_register_client()`, `omapfb_unregister_client()`, `omapfb_notify_clients()`, and `omapfb_write_first_pixel()`.

## Control Flow
`omapfb_init()` parses boot/module options and registers the platform driver. `omapfb_probe()` registers a dummy DSS clock device and defers real initialization until a panel registers. `omapfb_do_probe()` validates resources/platform data, allocates `omapfb_device`, gets internal/external IRQs, selects controller, initializes the panel, controller, planes, mode, update mode, panel enable, sysfs, and framebuffer registration. fbdev callbacks validate modes, pan, set colors, blank/unblank, mmap, and synchronize through controller hooks. The ioctl path handles update windows, plane/memory setup/query, color key, caps, mirror, update mode, sync, and panel/controller tests.

## Dependencies
The file depends on platform devices, fbdev core, sysfs, user-copy helpers, OMAP DMA optional tuning, OMAP1 CPU detection, `omapfb.h`, and `lcdc.h`. It assumes exactly one plane in this private header.

## Integration Points
Panel files call `omapfb_register_panel()`. Controller files implement `lcd_ctrl` operations consumed here. `lcdc.c` allocates framebuffer memory described by `fbdev->mem_desc`. `lcd_mipid.c` uses `omapfb_write_first_pixel()` for panel testing.

## Risks
The probe flow is singleton-based (`fbdev_pdev`, `fbdev_panel`, `omapfb_dev`) and assumes one framebuffer device. Many operations depend on controller callback availability. User ioctl inputs are clipped/validated, but setup paths can still delegate invalid combinations to controller `BUG()` paths. The source snapshot contains duplicated declarations/lines and an extra brace in visible excerpts, so compilation should be explicitly checked in this repository.

## Test/Build Signals
Build signals include successful fbdev operation table compilation and exported symbols resolving from panel/controller files. Runtime signals include `omapfb: configured for panel ...`, `Framebuffer initialized`, sysfs files under caps/panel/ctrl, framebuffer registration, and working `OMAPFB_UPDATE_WINDOW` or auto-update display output.
