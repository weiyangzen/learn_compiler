# Research: sources/linux/drivers/video/fbdev/omap/omapfb.h

## Purpose
This header is the private contract for the legacy OMAP framebuffer implementation. It defines panel, controller, external-interface, memory, notifier, plane, and device structures used by the OMAP1 fbdev files in this subset.

## Important APIs/Data Structures
Key structures are `omapfb_mem_region`, `omapfb_mem_desc`, `lcd_panel`, `extif_timings`, `lcd_ctrl_extif`, `omapfb_notifier_block`, `lcd_ctrl`, `omapfb_plane_struct`, and `omapfb_device`. `lcd_panel` describes fixed panel timings and optional lifecycle/backlight/test callbacks. `lcd_ctrl` abstracts the display controller operations. `lcd_ctrl_extif` abstracts an external bus such as SoSSI. Constants define OMAPFB events, LCD signal flags, TFT flag, and one-plane limits.

## Control Flow
The header does not execute code, but it shapes all legacy control flow: panels register descriptors, `omapfb_main.c` selects a controller, controller init allocates memory, fbdev callbacks call `lcd_ctrl` operations, and external controllers use `lcd_ctrl_extif` for register and framebuffer transfers.

## Dependencies
It includes Linux framebuffer and mutex headers plus the public `<linux/omapfb.h>` ioctl/capability definitions. It declares `extern struct lcd_ctrl omap1_lcd_ctrl`, though this subset also uses `omap1_int_ctrl` from `lcdc.h`.

## Integration Points
Every OMAP1 file in this work item includes or depends on this header. `lcd_ams_delta.c`, `lcd_palmte.c`, and `lcd_mipid.c` provide `lcd_panel` instances. `lcdc.c` and `hwa742.c` provide `lcd_ctrl` instances. `sossi.c` provides `lcd_ctrl_extif`.

## Risks
The design assumes a single plane (`OMAPFB_PLANE_NUM 1`) and a singleton-style global framebuffer/panel registration flow. Callback-rich structures make null checks important in callers. The split between public `linux/omapfb.h` and private `omapfb.h` means ABI changes must preserve ioctl-visible fields elsewhere.

## Test/Build Signals
Build signals include consistent struct field usage across all legacy OMAP fbdev sources. Runtime validation is indirect through panel registration, controller selection, fbdev ioctl handling, backlight sysfs, update mode changes, and notifier events.
