# Research: sources/linux/arch/arm/mach-omap1/board-sx1.c

## Purpose
Main board file for the Siemens SX1. It exposes Sofia I2C control helpers as exported symbols, registers flash and keypad devices, configures USB and MMC bring-up, and initializes a few simple GPIO-controlled board functions.

## Important APIs/Data Structures
- Exported helper functions: `sx1_i2c_read_byte()`, `sx1_i2c_write_byte()`, `sx1_setkeylight()`, `sx1_setbacklight()`, `sx1_setmmipower()`, and `sx1_setusbpower()`.
- `sx1_keymap` and `omap_kp_platform_data`: keypad matrix mapping.
- `sx1_partitions` and `physmap_flash_data`: board flash geometry and partitions.
- `sx1_gpio_table`: lookup names for `irda_off`, `switch`, and `usb_on`.

## Control Flow
- The exported I2C helpers wrap a one-byte command protocol against the Sofia chip and are reused by other SX1 board glue such as `board-sx1-mmc.c`.
- `omap_sx1_init()` muxes UARTs, registers static devices, initializes serial/I2C/USB/MMC, then drives a few GPIO outputs to default states before forwarding LCD setup to `omapfb`.
- USB power intentionally is not enabled through the Sofia helper during init because the I2C layer is not ready at that point.

## Dependencies
- Depends on `board-sx1.h` for Sofia register definitions and on `flash.h`, `mux.h`, `hardware.h`, `usb.h`, and `common.h`.
- Uses shared OMAP1 helpers for serial, I2C, USB, MMC, and framebuffer configuration.

## Integration Points
- Exports the Sofia helper symbols for other board-local modules and potential drivers.
- Calls `sx1_mmc_init()` from `board-sx1-mmc.c`, making that file the MMC policy extension point for this board.

## Risks
- The I2C helper API is simple and synchronous; any bus failure affects power, backlight, keypad light, USB power, and MMC power paths.
- GPIO defaults are applied by name through lookup tables, so a mismatch between board wiring and lookup labels will silently leave hardware in the wrong state.
- Flash and keypad registration are static; there is little defensive probing beyond the generic driver layer.

## Test/Build Signals
- Build signals include successful symbol export and optional MMC integration.
- Runtime signals are visible keypad/light control via Sofia registers, flash registration, MMC bring-up, and successful serial/USB/LCD initialization in machine boot.
