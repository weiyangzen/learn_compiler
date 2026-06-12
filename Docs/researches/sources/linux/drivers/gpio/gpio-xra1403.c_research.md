# Research: sources/linux/drivers/gpio/gpio-xra1403.c

## Purpose

This file implements a GPIO expander driver for the EXAR XRA1403 SPI device. It exposes 16 GPIO lines and uses regmap over SPI to access direction, state, output control, pull-up, interrupt, and filter registers.

## Important APIs/Data Structures

`struct xra1403` stores the regmap and embedded gpio chip. Register constants include `XRA_GSR`, `XRA_OCR`, `XRA_GCR`, `XRA_PUR`, `XRA_IER`, `XRA_ISR`, `XRA_REIR`, and `XRA_FEIR`. `xra1403_regmap_cfg` describes 8-bit registers and 8-bit values. GPIO callbacks are `xra1403_direction_input`, `xra1403_direction_output`, `xra1403_get_direction`, `xra1403_get`, and `xra1403_set`, with optional `xra1403_dbg_show`.

## Control Flow

Probe creates a regmap for the SPI device, allocates private state, initializes the gpio chip with dynamic base, 16 lines, sleepable callbacks, optional debug hook, and registers it with `devm_gpiochip_add_data`. Direction input sets the configuration bit for the pin. Direction output writes the desired value and clears the configuration bit. Get reads GPIO state, set updates output-control bits, and get_direction reads the configuration register.

## Dependencies

The driver depends on SPI device registration, regmap over SPI, gpiolib, OF and SPI device ID tables, seq_file for optional debug output, and module SPI driver helpers.

## Integration Points

It binds SPI IDs and OF compatible `"exar,xra1403"`. GPIO consumers interact with a 16-line expander chip under the SPI device. Debugfs integration is through the gpio chip's `dbg_show` hook when enabled.

## Risks

All GPIO access goes over SPI and can sleep. Direction-output writes value before switching direction, which is good for avoiding output glitches but depends on successful regmap updates. The driver does not implement IRQ support despite interrupt-related registers existing. Regmap setup must match the device's register/value width.

## Test/Build Signals

Build signals are `MODULE_DEVICE_TABLE(spi, xra1403_ids)`, `MODULE_DEVICE_TABLE(of, xra1403_spi_of_match)`, `module_spi_driver(xra1403_driver)`, and `MODULE_DESCRIPTION("GPIO expander driver for EXAR XRA1403")`. Runtime checks should cover SPI regmap creation, 16-line registration, direction get/set behavior, output value writes, and debug register dumps when enabled.
