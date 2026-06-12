# Research: sources/linux/drivers/video/fbdev/cobalt_lcdfb.c

## Purpose
This file implements a small fbdev driver for the Cobalt server text LCD. Unlike pixel framebuffers, it exposes a 16x2 character display as an fbdev text device, with custom read, write, blank, and cursor operations that drive LCD control/data registers.

## Important APIs and Data Structures
The display geometry is fixed by `LCD_XRES_MAX`, `LCD_YRES_MAX`, and `LCD_CHARS_MAX`. `cobalt_lcdfb_fix` describes a `FB_TYPE_TEXT`, `FB_AUX_TEXT_MDA`, mono framebuffer. `cobalt_lcd_fbops` supplies custom `fb_read`, `fb_write`, `fb_blank`, and `fb_cursor` plus generic I/O-memory drawing/mmap helpers where appropriate.

## Control Flow
Probe allocates `fb_info`, maps the single platform resource as `screen_base`, fills fixed screen metadata, registers the framebuffer, stores driver data, clears and resets the LCD, then logs registration. Reads and writes clamp file offsets to the 32-character display, wait for the LCD not-busy bit, set the text cursor address, and transfer one byte at a time, wrapping from address `0x0f` to `0x40` for the second row.

## Dependencies
The driver depends on platform-device resources, I/O memory accessors, fbdev core registration, user-copy helpers, sleep/delay APIs for LCD timing, and signal state to turn interrupted sleeps into restartable system calls.

## Integration Points
It binds to a platform driver named `cobalt-lcd`. The fbdev character device dispatches read/write/ioctl/mmap calls into this driver's `fb_ops`, and cursor positioning is consumed by fbcon or users issuing `FBIO_CURSOR`.

## Risks
The LCD busy wait uses a short 10 ms retry window and can return `-EBUSY` under slow hardware. The display is text-addressed, so generic pixel assumptions are not valid despite some generic I/O-memory operation macros being present. Cursor operations only support `FB_CUR_SETPOS` plus enable/disable.

## Test and Build Signals
Build coverage requires fbdev, platform bus, and I/O memory APIs. Runtime signals include successful registration as `cobalt-lcd`, `/proc/fb` showing the fixed ID, correct 16-character row wrapping during read/write, blank mode toggling `LCD_ON`/`LCD_OFF`, and cursor bounds rejection for x >= 16 or y >= 2.
