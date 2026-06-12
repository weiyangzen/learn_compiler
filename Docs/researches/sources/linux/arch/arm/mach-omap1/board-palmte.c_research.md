# Research: sources/linux/arch/arm/mach-omap1/board-palmte.c

## Purpose
Board setup for the OMAP310-based Palm Tungsten E. It describes keypad, ROM partitions, LCD/backlight, touchscreen SPI device, USB detection GPIOs, and optional MMC controller wiring.

## Important APIs/Data Structures
- `palmte_keymap` and `omap_kp_platform_data`: keypad matrix layout.
- `palmte_rom_partitions` and `physmap_flash_data`: fixed flash partitioning for bootloader, kernel, and rootfs.
- `palmte_spi_info`: SPI child info for the TSC2102 touchscreen/audio chip with IRQ assigned later.
- `_palmte_mmc_config`: single-slot MMC declaration passed to `omap1_init_mmc()`.

## Control Flow
- `omap_palmte_init()` muxes three UARTs, registers board devices, resolves touchscreen and USB/DC GPIOs, and publishes the SPI device table.
- It then calls shared serial, USB, and I2C bring-up helpers, forwards LCD configuration to `omapfb`, and optionally registers MMC through the shared OMAP1 device layer.
- The IRQ lookup table is only a naming bridge; actual device behavior is deferred to generic drivers after platform registration.

## Dependencies
- Depends on `flash.h`, `mux.h`, `mmc.h`, `hardware.h`, `usb.h`, and `common.h`.
- Uses physmap flash, keypad, omapfb, OMAP backlight, SPI, and MMC frameworks from the wider kernel.

## Integration Points
- `omapfb_set_lcd_config()` and `omap1_init_mmc()` are the main handoff points into shared OMAP1 infrastructure.
- GPIO lookup names `tsc2102_irq` and `usb_dc_irq` let generic drivers retrieve board wiring without DT.

## Risks
- IRQ resolution for the SPI touchscreen is dynamic; if the lookup or GPIO chip naming changes, the device will register without a working interrupt.
- UART muxing is explicit and board-local, so a mux regression can break console or serial peripherals before higher-level drivers load.
- MMC support is conditionally compiled, so storage availability changes with kernel config rather than only runtime hardware state.

## Test/Build Signals
- Build signals include successful compilation of optional `CONFIG_MMC_OMAP` paths and the SPI child registration table.
- Runtime signals are ROM device creation, touchscreen probe with IRQ, USB detection GPIO availability, LCD registration, and optional MMC enumeration.
