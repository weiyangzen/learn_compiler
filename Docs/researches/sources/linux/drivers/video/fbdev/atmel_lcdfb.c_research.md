# Research: sources/linux/drivers/video/fbdev/atmel_lcdfb.c

## Purpose

`atmel_lcdfb.c` is a platform framebuffer driver for the AT91/Atmel LCD Controller. It parses display configuration from device tree, allocates or maps framebuffer memory, programs LCDC DMA/timing/pixel-format registers, exposes fbdev callbacks, manages clocks, regulators/GPIO power, optional contrast/backlight, interrupts, suspend/resume, and driver removal.

## Important APIs and Data Structures

- `struct atmel_lcdfb_config` captures SoC feature differences: alternate pixel clock, horizontal-value calculation, and old intensity-bit format.
- `struct atmel_lcdfb_info` is the driver-private state: `fb_info`, MMIO base, IRQ, work item, clocks, backlight, pseudo palette, platform data, SoC config, and LCD regulator.
- `struct atmel_lcdfb_power_ctrl_gpio` links optional power-control GPIO descriptors in `pdata->pwr_gpios`.
- `atmel_lcdfb_ops` provides `fb_check_var`, `fb_set_par`, `fb_setcolreg`, `fb_blank`, and `fb_pan_display`.
- Register access goes through `lcdc_readl()` and `lcdc_writel()` wrappers around raw MMIO accesses.

## Control Flow

`atmel_lcdfb_probe()` allocates `fb_info`, initializes modelist and device-tree data via `atmel_lcdfb_of_init()`, obtains regulator and clocks, chooses the first modelist mode, validates it with `atmel_lcdfb_check_var()`, maps LCDC registers, allocates or maps framebuffer memory, initializes contrast/backlight, requests IRQ, initializes a reset work item, programs hardware through `atmel_lcdfb_set_par()`, registers the framebuffer, and powers on the LCD.

`atmel_lcdfb_check_var()` chooses a mode if `pixclock` or bpp is missing, validates pixel clock against `lcdc_clk`, aligns x resolution to four pixels, verifies framebuffer size, clamps timing fields to register limits, enforces nonzero sync/margin values, and fills bitfields for 1/2/4/8/16/24/32 bpp depending on wiring mode and SoC intensity-bit behavior.

`atmel_lcdfb_set_par()` stops the controller, sets `fix.visual` and line length, updates DMA base, programs DMA frame config, pixel clock divider, LCDCON2 pixel size/sync polarity, vertical/horizontal timings, frame size, FIFO threshold, interrupt mask/enables, waits for DMA idle, and restarts the controller.

Interrupt handling reads `ATMEL_LCDC_ISR`, schedules `atmel_lcdfb_task()` on FIFO underflow to reset the controller in sleepable context, clears interrupts, and returns handled. Suspend disables interrupts/backlight/power/clocks; resume restarts clocks, LCDC, power, contrast, and error interrupts.

## Dependencies

The driver depends on platform-device, DMA mapping, IRQ, clock, fbdev, backlight, GPIO descriptor, device-tree, regulator, and videomode APIs. Hardware constants and platform data come from `<video/atmel_lcdc.h>`. It expects device tree properties including a `display` phandle, `bits-per-pixel`, `atmel,guard-time`, `atmel,lcdcon2`, `atmel,dmacon`, optional wiring/backlight properties, display timings, optional power-control GPIOs, and a compatible string matching `atmel_lcdfb_dt_ids`.

## Integration Points

- Registered through `module_platform_driver(atmel_lcdfb_driver)` with compatible strings for several AT91 SoCs.
- Integrates with fbdev through `register_framebuffer()`, colormap allocation, panning by DMA base update, and pseudo palette support.
- Integrates with board power either through `pdata->atmel_lcdfb_power_control()`/GPIOs or an optional `lcd` regulator.
- Optional backlight support uses LCDC contrast PWM registers and `backlight_device_register()`.

## Risks

- The local source as inspected contains suspicious syntax-level fragments: an extra closing brace near the `CONFIG_BACKLIGHT_ATMEL_LCDC` fallback section, a duplicated assignment-looking line in `atmel_lcdfb_set_par()`, and an extra brace near the start of `atmel_lcdfb_of_init()`. These are build-risk signals in this subset as provided.
- `atmel_lcdfb_set_par()` writes many hardware registers and sleeps while waiting for idle; callers must remain in sleepable context.
- Pixel clock divider rounding mutates `info->var.pixclock`, so mode reporting may differ from the requested timing.
- Device-tree failures abort probe; missing or malformed display nodes, timings, or required Atmel properties are fatal.
- Underflow recovery resets hardware asynchronously, so concurrent mode changes or power transitions need careful ordering.

## Test and Build Signals

- Build signal is compilation under an Atmel/AT91 configuration with fbdev, OF, clock, regulator, GPIO, and optional backlight configs.
- Probe logs should show framebuffer memory, mapped LCDC address, IRQ, and registered fb node.
- Runtime checks should include DT parsing, both allocated and preallocated framebuffer memory paths, mode validation for supported bpp values, panning updates, palette programming for truecolor/pseudocolor/mono, FIFO-underflow reset work, blank/powerdown, and suspend/resume.
