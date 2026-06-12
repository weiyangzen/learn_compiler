# Research: sources/linux/arch/arm/mach-omap1/fb.c

## Purpose
Minimal shared framebuffer registration layer for OMAP1 boards. It only registers the `omapfb` platform device after a board file supplies LCD wiring information.

## Important APIs/Data Structures
- `omapfb_config`: static `omapfb_platform_data` used as the device platform data.
- `omap_fb_resources`: IRQ resources for LCD controller and SoSSI match interrupts.
- `omapfb_set_lcd_config()`: board-facing API that copies an `omap_lcd_config` and flips the configured flag.

## Control Flow
- Board files call `omapfb_set_lcd_config()` during their machine init.
- `omap_init_fb()` runs at `arch_initcall`, checks `omapfb_lcd_configured`, and only then registers the `omapfb` platform device.
- When `CONFIG_FB_OMAP` is disabled, the setter compiles to an empty stub.

## Dependencies
- Depends on `irqs.h` for interrupt numbers and on generic `omapfb` data structures.
- Used by multiple board files in this subset such as AMS Delta, Nokia 770, PalmTE, and SX1.

## Integration Points
- Acts as the bridge from board-local LCD descriptions to the generic OMAP framebuffer driver.
- Exposes a simple “configure first, register later” contract that decouples board init timing from the common device initcall.

## Risks
- If a board forgets to call `omapfb_set_lcd_config()`, the framebuffer device simply never appears.
- The static platform-data model assumes a single global framebuffer configuration, which is fine for OMAP1 boards but not very flexible.

## Test/Build Signals
- Build signals are successful compilation of the `CONFIG_FB_OMAP` and stub cases.
- Runtime signal is presence or absence of the `omapfb` platform device matching whether a board supplied LCD config.
