# Research: sources/linux/arch/arm/mach-omap1/board-nokia770.c

## Purpose
Board initialization for the Nokia 770. It wires keypad, LCD, touchscreen, MMC2, CBUS-attached power chips, USB, serial wake GPIOs, and several software-node backed GPIO descriptions into the OMAP1 machine model.

## Important APIs/Data Structures
- `nokia770_keymap` and `omap_kp_platform_data`: matrix-keypad layout for the front-panel keys.
- `spi_board_info` entries for `lcd_mipid` and `ads7846`, both augmented with `software_node` properties.
- `omap_mmc_platform_data nokia770_mmc2_data`: declares that only MMC controller 2 is used.
- `nokia770_cbus_device` plus `i2c_board_info` entries for `retu` and `tahvo`.

## Control Flow
- `omap_nokia770_init()` first unmasks the SleepX MPUIO path in raw registers, then registers software nodes and static devices.
- It resolves GPIO descriptors into IRQ numbers for ADS7846, Retu, and Tahvo before registering SPI and CBUS/I2C devices.
- Shared helpers then initialize serial, I2C bus 1, USB, MMC2, and optional CBUS GPIO emulation.

## Dependencies
- Uses `mux.h`, `clock.h`, `mmc.h`, `hardware.h`, and `common.h` from the OMAP1 layer.
- Depends on generic GPIO lookup, software node, SPI, I2C, keypad, LCD MIPID, touchscreen, and MMC frameworks.

## Integration Points
- `hwa742_dev_init()` adds a clock alias so the LCD controller can resolve `"hwa_sys_ck"` to `"bclk"`.
- `mipid_dev_init()` forwards board LCD wiring into `omapfb_set_lcd_config()`.
- `nokia770_mmc_init()` feeds controller 2 into shared `omap1_init_mmc()`, so this board depends on the common MMC device registrar rather than open-coding resources.

## Risks
- IRQ assignment depends on lookup-table names and GPIO chip numbering matching the synthetic node names exactly.
- The raw SleepX register pokes are board-specific and bypass abstraction layers, so they are easy to regress if addresses or semantics change.
- CBUS support is conditional; when disabled, Retu/Tahvo integration is intentionally absent.

## Test/Build Signals
- Build signals are successful inclusion of optional blocks behind `CONFIG_MMC_OMAP` and `CONFIG_I2C_CBUS_GPIO`.
- Runtime signals include SPI child creation with valid IRQs, MMC2 registration, `retu`/`tahvo` I2C population, and USB/serial startup during machine init.
