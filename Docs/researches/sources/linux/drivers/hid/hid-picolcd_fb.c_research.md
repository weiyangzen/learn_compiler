# Research: sources/linux/drivers/hid/hid-picolcd_fb.c

## Purpose

This file exposes the PicoLCD 256x64 monochrome display as a Linux framebuffer. It translates fbdev screen memory into the PicoLCD controller/tile wire format and sends only changed tiles through HID output reports.

## Important APIs and Data Structures

Constants define `PICOLCDFB_WIDTH`, `PICOLCDFB_HEIGHT`, `PICOLCDFB_SIZE`, update-rate limits, and static fb fix/var screeninfo. `struct picolcd_fb_data` stores the PicoLCD pointer, deferred update rate, bpp, force/ready flags, last-sent `vbitmap`, and user-visible `bitmap`.

Key functions are `picolcd_fb_send_tile()`, `picolcd_fb_update_tile()`, `picolcd_fb_update()`, `picolcd_fb_reset()`, `picolcd_init_framebuffer()`, and `picolcd_exit_framebuffer()`. fbdev integration uses `FB_GEN_DEFAULT_DEFERRED_SYSMEM_OPS`, `fb_deferred_io`, and a sysfs `fb_update_rate` attribute.

## Control Flow

Initialization allocates one `fb_info` object with embedded deferred-IO data, pseudo palette, `picolcd_fb_data`, and vbitmap storage, then vmallocs the screen buffer. It sets fb ops, default 1-bpp mode, optional backlight/LCD pointers, resets the LCD, creates `fb_update_rate`, initializes deferred IO, and registers the framebuffer.

Framebuffer writes schedule deferred work. `picolcd_fb_update()` translates each of four chips by eight tiles, compares against the last sent vbitmap unless forced, throttles output with `hid_hw_wait()` when enough reports are queued, and sends changed tiles as `REPORT_LCD_CMD_DATA` plus `REPORT_LCD_DATA`. `picolcd_set_par()` converts existing screen contents when switching between 1-bpp packed and 8-bpp grayscale modes.

Teardown removes the sysfs attribute, disconnects the fb data from the HID device under lock, flushes delayed work, clears `data->fb_info`, and unregisters the framebuffer.

## Dependencies

The file depends on HID core, fbdev, deferred IO, vmalloc, module infrastructure, and shared PicoLCD report helpers. It optionally integrates with PicoLCD backlight and LCD class devices through fields in `fb_info`.

## Integration Points

`hid-picolcd_core.c` initializes this module in LCD mode, calls `picolcd_fb_refresh()` after resets, and calls `picolcd_fb_reset()` on reset-resume. Debugfs reset commands can request framebuffer reset. The framebuffer appears to user space as `picolcdfb`.

## Risks

Framebuffer update code crosses multiple locks: `info->lock`, `fbdata->lock`, and `data->lock`. Teardown safety depends on nulling `fbdata->picolcd` and flushing deferred work before memory can disappear. Tile translation is tightly coupled to the LCD's controller layout. The 1-bpp to 8-bpp conversion uses temporary memory sized by bpp and must preserve `PICOLCDFB_SIZE` assumptions.

## Test and Build Signals

Build requires fbdev and `CONFIG_HID_PICOLCD_FB`. Runtime validation includes framebuffer registration, writes appearing on the LCD, 1-bpp and 8-bpp mode changes, update-rate sysfs bounds, reset clearing or refreshing display content, and clean unload with no deferred work use-after-free.
