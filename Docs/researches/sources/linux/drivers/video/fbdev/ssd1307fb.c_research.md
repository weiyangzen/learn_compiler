# Research: sources/linux/drivers/video/fbdev/ssd1307fb.c

## Purpose
`ssd1307fb.c` implements an I2C fbdev driver for Solomon SSD1305/SSD1306/SSD1307/SSD1309 monochrome OLED controllers. It exposes a 1 bpp sysmem framebuffer, converts dirty regions from fbdev's horizontal bit layout into the controller's vertical page format, initializes panel timing and power-related registers from firmware properties, and exposes contrast through the backlight subsystem.

## Important APIs/Data Structures
`struct ssd1307fb_deviceinfo` holds per-controller defaults for VCOMH, display clock divider/frequency, and whether PWM or charge pump support is needed. `struct ssd1307fb_par` stores firmware-derived panel flags, geometry, offsets, timing, precharge, lookup table, I2C client, `fb_info`, PWM, reset GPIO, optional VBAT regulator, and cached column/page ranges. `struct ssd1307fb_array` prepends an I2C control byte to command/data payloads. `ssd1307fb_fix`, `ssd1307fb_var`, `ssd1307fb_ops`, and `ssd1307fb_bl_ops` define fbdev and backlight behavior.

## Control Flow
Probe allocates `fb_info`, reads match data and firmware properties, gets optional reset GPIO and VBAT regulator, allocates zeroed framebuffer pages, allocates deferred-I/O state, initializes `fb_info`, resets and powers the panel, runs `ssd1307fb_init()`, registers a backlight device, then registers the framebuffer. Initialization optionally enables PWM, programs contrast, remap and COM direction, multiplex ratio, display offset, clock, area/low-power mode, precharge, COM pins, VCOMH, charge pump, lookup table, horizontal addressing, clears the display, and turns it on. Damage callbacks call either full-display update or rectangular update; `ssd1307fb_update_rect()` repacks sysmem bits into controller page bytes and writes them over I2C.

## Dependencies
The driver depends on I2C transfers, fbdev deferred sysmem helpers, firmware property APIs, optional GPIO reset, optional regulator, optional PWM, backlight registration, page allocation, and user-access support through fbdev helpers. OF match entries provide the device-specific defaults for the four supported Solomon controller compatibles. The `refreshrate` module parameter controls deferred I/O delay as `HZ / refreshrate`.

## Integration Points
Framebuffer clients write to `info->screen_buffer`; deferred I/O and generated sysmem operations translate damage into I2C display updates. Device tree or generic firmware properties configure width, height, page/column/COM offsets, precharge values, lookup table, segment/COM remap flags, low-power mode, display clock values, reset GPIO, and VBAT regulator. The backlight device maps brightness directly to OLED contrast commands.

## Risks
I2C update bandwidth is low and the default full-display damage-range path can be expensive for frequent writes. `refreshrate` is not guarded against zero before `HZ / refreshrate`. Optional PWM cleanup calls `pwm_disable()` and `pwm_put()` even when a controller type did not require PWM, so null handling depends on PWM helper behavior. Cached column/page ranges assume no out-of-band controller address-mode changes. The source in this tree contains a duplicated charge-pump expression line in `ssd1307fb_init()`, which should be checked by the compiler.

## Test/Build Signals
Build signal is successful compilation with I2C, fbdev deferred sysmem helpers, backlight, GPIO consumer, regulator, PWM, and firmware property support. Probe-time signals include valid compatible match data, framebuffer allocation sized as `ceil(width / 8) * height`, reset/regulator success when present, successful command sequence, backlight registration, and framebuffer registration. Runtime signals include display-on/off blanking, contrast changes via backlight brightness, correct rectangular updates across page boundaries and partial final pages, clean removal that turns the display off, disables power resources, cleans deferred I/O, and frees framebuffer pages.
