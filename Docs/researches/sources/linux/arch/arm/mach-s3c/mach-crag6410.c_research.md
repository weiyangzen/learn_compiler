# Research: sources/linux/arch/arm/mach-s3c/mach-crag6410.c

## Purpose
serial port setup.

## Important APIs/Data Structures
- functions: crag6410_lcd_power_set, crag6410_map_io, crag6410_cfg_sdhci0, crag6410_machine_init
- data structures: s3c2410_uartcfg, pwm_lookup, platform_pwm_backlight_data, platform_device, s3c_fb_pd_win, fb_videomode, s3c_fb_platdata, matrix_keymap_data
- static tables/arrays: crag6410_pwm_lookup, crag6410_keymap, crag6410_gpio_keys, crag6410_dm9k_resource, crag6410_mmgpio_resource, crag6410_mmgpio_props, wallvdd_consumers, vddarm_consumers
- macros/constants: UCON, ULCON, UFCON

## Control Flow
The main callable path is organized around crag6410_lcd_power_set, crag6410_map_io, crag6410_cfg_sdhci0, crag6410_machine_init. Registration hooks such as WLF_CRAGG_6410 connect the file into kernel init or machine-description dispatch. Runtime setup largely consists of constructing static device descriptors and registering them with the relevant platform, I2C, or SPI core.

## Dependencies
- include dependencies: <linux/kernel.h>, <linux/list.h>, <linux/serial_core.h>, <linux/serial_s3c.h>, <linux/platform_device.h>, <linux/fb.h>, <linux/io.h>, <linux/init.h>, <linux/input-event-codes.h>, <linux/gpio.h>, <linux/gpio/machine.h>, <linux/leds.h>
- depends on ARM machine-description infrastructure from `asm/mach/arch.h`
- depends on the platform bus and static device registration model
- depends on I2C board-info registration

## Integration Points
- init or machine hooks: WLF_CRAGG_6410
- publishes board-specific I2C devices to bus instantiation code
- contributes GPIO lookup mappings that other drivers consume by logical function name

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- GPIO numbering and active polarity are board-specific, so stale assumptions can invert power rails, reset lines, or key scanning logic.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Boot-time signals include the machine matching correctly, devices probing, and board-specific resources appearing without registration errors.
