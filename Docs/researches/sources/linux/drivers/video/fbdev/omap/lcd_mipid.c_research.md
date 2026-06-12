# Research: sources/linux/drivers/video/fbdev/omap/lcd_mipid.c

## Purpose
This file implements a SPI-driven MIPI DBI-C/DCS-compatible LCD panel for the legacy OMAP framebuffer stack. It detects known display IDs, registers an `lcd_panel`, controls sleep/display state, backlight, ESD checks, and a simple RGB interface test.

## Important APIs/Data Structures
`struct mipid_device` stores panel state, revision, saved backlight, guard timing, reset GPIO, `omapfb_device`, SPI device, mutex, embedded `lcd_panel`, delayed ESD work, and a panel-specific ESD callback. `mipid_panel` provides fixed default timings and panel callbacks. SPI command helpers include `mipid_transfer()`, `mipid_cmd()`, `mipid_write()`, and `mipid_read()`.

## Control Flow
`mipid_spi_probe()` allocates state, gets the reset GPIO, configures SPI mode, copies the template panel, detects the display ID, and registers the panel with `omapfb_register_panel()`. `mipid_init()` links the panel to `omapfb`, initializes work and mutexes, and detects whether the bootloader left the panel enabled. `mipid_enable()` exits sleep, sends the initialization string, turns display on, restores backlight, and starts ESD work. `mipid_disable()` cancels ESD work, saves and blanks backlight, turns display off, and enters sleep. ESD work periodically runs LS041Y3-specific diagnostic reads and may recover by sleep cycling.

## Dependencies
The driver depends on SPI, GPIO descriptors, delayed work, `linux/platform_data/lcd-mipid.h`, and the legacy `omapfb.h` panel/test APIs. Backlight is delegated to platform-data callbacks rather than a backlight class device.

## Integration Points
The registered `lcd_panel` is consumed by `omapfb_main.c`. `mipid_run_test()` calls `omapfb_write_first_pixel()` and reads back RGB DCS values to verify the parallel RGB path. Backlight sysfs in `omapfb_main.c` reaches this driver through `set_bklight_level`, `get_bklight_level`, and `get_bklight_max`.

## Risks
`mipid_spi_probe()` leaks the allocated `mipid_device` if reset GPIO acquisition fails before the `free_md` path. `set_data_lines()` lacks a default assignment before `mipid_write()` for unsupported data-line values. SPI transfers use 9-bit framing assumptions and custom read timing. ESD recovery runs under the panel mutex and can sleep.

## Test/Build Signals
Build requires SPI and the legacy OMAP fbdev panel path. Runtime signals include MIPI display ID logging, panel revision logging, successful `omapfb` panel registration, backlight sysfs behavior, and `MIPID_TEST_RGB_LINES` passing through the LCD test ioctl.
